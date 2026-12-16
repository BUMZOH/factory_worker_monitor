# Windowsのスマート アプリ コントロールによるPythonアプリの動作不良と対策

調査日：2026年12月13日

## 1. はじめに

Pythonで開発した工場内の作業者監視アプリ（factory_worker_monitor）において、ネットワークカメラの交換後にYOLOによる人物検出ができなくなった。

当初はPyTorchとtorchvisionのバージョン不整合を疑ったが、段階的な切り分けとWindowsのイベントログの調査により、Windowsのスマート アプリ コントロール（Smart App Control、以下SAC）が原因であることが判明した。

SACをオフにしたところ、プログラムの修正、ライブラリの再インストール、仮想環境の再作成を一切行わずに復旧した。

本資料は今回の調査経緯、原因、対策、今後の開発・運用上の注意点をまとめたものである。

## 2. 発生環境

| 項目 | 内容 |
|---|---|
| OS | Windows |
| アプリ | factory_worker_monitor |
| 対象プログラム | app/detect_worker.py |
| 用途 | ネットワークカメラによる人物検出 |
| Python | 3.13 |
| 仮想環境 | .venv |
| torch | 2.14.0+cpu |
| torchvision | 0.29.0+cpu |
| ultralytics | 8.4.152 |
| ultralytics-platform | 0.1.41 |
| ultralytics-thop | 2.1.6 |
| pip | 26.2.1 |
| 推論環境 | CPU |

作業ディレクトリ：

```text
C:\myProgram\GitHub\factory_worker_monitor
```

バージョン情報は今回の実測値であり、新規環境への推奨バージョンを示すものではない。

## 3. 発生したエラー

```text
RuntimeError: operator torchvision::nms does not exist
```

エラーは detect_worker.py の563行目付近のYOLO推論処理で発生した。

NMS（Non-Maximum Suppression、非最大値抑制）とは、物体検出で同じ対象に対して生成された重複する検出枠を整理する処理である。一般に信頼度の高い枠を優先し、重なりの大きい枠を除外する。

今回のエラーは、NMS演算がPyTorchに登録されていないことを示している。カメラ映像の取得失敗を直接示すエラーではない。

一般的な原因候補は次のとおりである。

- torchとtorchvisionのバージョン不整合
- CPU版とCUDA版の混在
- ライブラリのインストール不良
- 意図しないPython環境の使用
- OSによるネイティブバイナリの読み込み拒否

## 4. 調査経緯

### 4.1 変化点の確認

作業者が認識していた変更はネットワークカメラの交換のみであった。カメラを交換するとIPアドレス、解像度、フレームレート、映像圧縮方式などは変化し得るが、通常はPythonライブラリの構成を変更しない。

直前にはGitの状態確認も行っており、ローカルはorigin/mainより4コミット遅れ、app/settings.jsonに未コミットの変更があった。ただし、実際にpullを完了したかは今回の記録では確認されていない。

そこで、カメラやアプリ本体に依存しない方法で調査することにした。

### 4.2 torchvision単体の読み込み確認

PowerShellで仮想環境を有効にした状態で実行した。

```powershell
python -c "import torchvision; print(torchvision.__version__)"
```

結果：

```text
RuntimeError: operator torchvision::nms does not exist
```

トレースバックでは torchvision/_meta_registrations.py の `@torch.library.register_fake("torchvision::nms")` 付近でエラーが発生していた。

このテストではカメラに接続せず、アプリ本体も実行していない。したがって、今回のエラーはカメラ交換そのものに依存せず再現することが確認できた。また、トレースバックのパスから対象の.venv内のライブラリが使用されていることも確認できた。

### 4.3 pip.exeの実行拒否

ライブラリのバージョンを調べるため、次のコマンドを実行した。

```powershell
pip list | Select-String "torch|ultralytics"
```

結果：

```text
プログラム 'pip.exe' の実行に失敗しました:
アプリケーション制御ポリシーによってこのファイルがブロックされました。
```

これが原因特定の重要な手掛かりとなった。YOLOとは直接関係のないpip.exeまでブロックされていたため、Windowsのセキュリティ機能を疑うことにした。

### 4.4 python -m pipによるバージョン確認

```powershell
python -m pip list | Select-String "torch|ultralytics"
```

実測結果：

```text
torch                2.14.0
torchvision          0.29.0
ultralytics          8.4.152
ultralytics-platform 0.1.41
ultralytics-thop     2.1.6
```

`pip list` はpip.exeを起動するのに対し、`python -m pip list` は指定されたPythonインタープリタからpipモジュールを実行する。今回は後者で情報を取得できた。これは診断用の読み取り操作であり、組織のセキュリティポリシーを回避してソフトウェアを導入することを推奨するものではない。

### 4.5 torchとCUDAの確認

```powershell
python -c "import torch; print(torch.__version__); print(torch.version.cuda); print(torch.cuda.is_available())"
```

実測結果：

```text
2.14.0+cpu
None
False
```

CPU版のtorchが正常に読み込まれている。CPU推論を行う今回の環境ではNoneとFalseは異常ではない。

この段階ではtorchvisionのCPU版・CUDA版の区別はまだ確認できていなかった。

### 4.6 Windowsのイベントログ調査

次のPowerShellコマンドを実行した。

```powershell
Get-WinEvent -LogName "Microsoft-Windows-CodeIntegrity/Operational" -MaxEvents 20 | Format-List TimeCreated, Id, Message
```

各部分の意味：

| 記述 | 意味 |
|---|---|
| Get-WinEvent | Windowsのイベントログを取得する |
| -LogName | 対象ログを指定する |
| -MaxEvents 20 | 最大20件のイベントを取得する |
| パイプ（縦棒） | 取得結果を次のコマンドに渡す |
| Format-List | 指定項目を縦に並べて表示する |
| TimeCreated, Id, Message | 発生時刻、イベントID、詳細メッセージ |

実測結果の要約：

| 発生時刻 | ブロックされたファイル |
|---|---|
| 18:01:16 | torchvision/_C_stable.pyd |
| 18:04:05 | torchvision/_C_stable.pyd |
| 18:04:50 | .venv/Scripts/pip.exe |

記録されていたイベントID：

| ID | 今回のログの内容 |
|---|---|
| 3118 | Smart App Control Block Deteails（ログ原文の表記） |
| 3077 | コード整合性ポリシーによる読み込み拒否 |
| 3033 | 署名レベル要件を満たさないファイルの読み込み拒否 |
| 3089 | 関連イベントの署名情報 |

イベント3077のメッセージには、Pythonが次のファイルを読み込もうとして、署名要件またはコード整合性ポリシーにより拒否されたことが記録されていた。

```text
.venv\Lib\site-packages\torchvision\_C_stable.pyd
```

ポリシーID：`{0283ac0f-fff1-49ae-ada1-8a933130cad6}`

イベント3118と併せて、SACによるブロックを示す直接的な証拠が得られた。

## 5. エラー発生の仕組み

### 5.1 .pydファイルとは

Windowsにおける.pydは、Pythonから利用するネイティブ拡張モジュールである。DLLに似た形式で、C/C++などで実装された処理をPythonから利用できる。

torchvisionにはPythonコードだけでなく、NMSなどの演算を提供するネイティブバイナリも含まれている。今回、その読み込みがWindowsによって拒否された。

### 5.2 因果関係

```text
PythonアプリがYOLOの推論処理を実行
    ↓
torchvisionを読み込む
    ↓
_C_stable.pydを読み込もうとする
    ↓
Smart App Controlが読み込みを拒否
    ↓
必要なネイティブ演算が登録されない
    ↓
torchvision::nms が見つからない
    ↓
RuntimeErrorが発生
```

Pythonのエラーメッセージは最終的に発生した異常を示しているが、その根本原因であるWindowsのブロックまでは直接示していなかった。

## 6. スマート アプリ コントロールとは

Windows 11のセキュリティ機能であり、アプリや実行可能なコードの信頼性を判定し、悪意のあるものや信頼性を確認できないものの実行を制限する。署名やクラウドによる評価などが判断に利用される。

| 設定 | 概要 |
|---|---|
| オン | 信頼性の判定に基づいて実行を制限する |
| 評価 | PCの使用状況から適用の適否を評価する |
| オフ | SACによる保護を無効にする |

ブロックされたことだけで、そのファイルがマルウェアであるとは断定できない。一方で、安全であることが証明されたわけでもない。

## 7. 今回実施した対策

### 7.1 設定画面を開く

```text
Windowsの設定
  → プライバシーとセキュリティ
  → Windows セキュリティ
  → アプリとブラウザー コントロール
  → スマート アプリ コントロールの設定
```

### 7.2 SACをオフに変更する

今回、ユーザー自身がSACをオフに変更した。これ以外のプログラムやライブラリの修正は行っていない。

**注意：これは今回実施した復旧方法の記録であり、すべてのPCで無効化することを推奨するものではない。**

会社管理のPCでは管理者の承認を得ること。信頼できる配布元の署名付きバイナリの利用や、管理者による適切なアプリケーション制御方針の検討を優先する。SAC自体には通常、個別ファイルを許可する除外設定がない。

無効化するとPC全体の保護が一部弱くなる。Microsoft Defenderのウイルス対策機能とは別の機能なので、ウイルス対策まで無効化する必要はない。また、再有効化の可否や条件はWindowsのバージョン・更新状況に依存するため、変更前に確認すること。

## 8. 対策後の動作確認

### 8.1 pip.exe

```powershell
pip --version
```

実測結果：

```text
pip 26.2.1 from C:\myProgram\GitHub\factory_worker_monitor\.venv\Lib\site-packages\pip (python 3.13)
```

### 8.2 torchvision

```powershell
python -c "import torchvision; print(torchvision.__version__)"
```

実測結果：

```text
0.29.0+cpu
```

### 8.3 NMS演算の登録

```powershell
python -c "import torch; import torchvision; print(torch.ops.torchvision.nms)"
```

実測結果：

```text
torchvision.nms
```

この確認は演算が参照可能になったことを示す。演算そのものの実行テストとは異なる。

### 8.4 アプリ本体

最後にdetect_worker.pyを起動し、ユーザーが正常復旧を確認した。

| 確認項目 | 対策前 | 対策後 |
|---|---|---|
| pip.exe | 失敗 | 正常 |
| torchのimport | 正常 | 正常 |
| torchvisionのimport | 失敗 | 正常 |
| NMS演算の登録 | 異常 | 正常 |
| 人物検出アプリ | 動作不良 | 復旧 |
| SAC | ブロック発生 | オフ |

CPU版同士の構成であり、バージョン変更なしで復旧したことから、今回の直接原因はライブラリの不整合ではなくSACによる読み込み拒否であったと判断できる。

## 9. 今後の不具合調査手順

同様の問題が発生した場合は、以下の順序で調査する。

1. 最後に正常動作した時点と変化点を確認する。
2. エラーメッセージとトレースバックを保存する。
3. アプリから切り離した最小の再現テストを実施する。
4. Pythonの実行環境とライブラリの構成を確認する。
5. Windowsによる実行拒否の兆候があればイベントログを確認する。
6. 証拠に基づき対策を選択する。
7. 最小テストとアプリ本体の両方で復旧を確認する。

### 9.1 診断用コマンド集

```powershell
# Pythonの実行環境
python --version
python -c "import sys; print(sys.executable)"

# ライブラリの一覧と依存関係
python -m pip list | Select-String "torch|ultralytics"
python -m pip check

# torchとCUDA
python -c "import torch; print(torch.__version__); print(torch.version.cuda); print(torch.cuda.is_available())"

# torchvisionとNMS
python -c "import torchvision; print(torchvision.__version__)"
python -c "import torch; import torchvision; print(torch.ops.torchvision.nms)"

# Windowsのコード整合性ログ
Get-WinEvent -LogName "Microsoft-Windows-CodeIntegrity/Operational" -MaxEvents 20 | Format-List TimeCreated, Id, Message
```

`pip check` は依存関係の宣言上の矛盾を確認するもので、ネイティブバイナリの読み込み拒否やCPU/CUDA構成の不整合を必ず検出できるわけではない。今回の記録にはpip checkの実行結果は残っていない。

### 9.2 ブロックイベントに絞り込む方法（追加の参考）

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Microsoft-Windows-CodeIntegrity/Operational'
    Id = 3077, 3033, 3118
    StartTime = (Get-Date).AddDays(-1)
} | Format-List TimeCreated, Id, Message
```

直近24時間の対象イベントを取得する例である。今回実行したコマンドの応用であり、この追加コマンド自体の実機動作は未確認である。必要に応じてイベント3089の署名情報も確認する。

GUIではイベントビューアーの「アプリケーションとサービス ログ → Microsoft → Windows → CodeIntegrity → Operational」から確認できる。

## 10. 工場PCへの展開・運用方針

現場PCで長時間稼働するPythonアプリでは、プログラムやライブラリだけでなくOS側の実行制御も管理対象とする。

- Python・ライブラリのバージョンと仮想環境を記録する。
- ライブラリは信頼できる配布元から入手する。
- SACなどのセキュリティ設定と管理方針を確認する。
- 展開時にimport、主要演算、アプリ本体の動作を確認する。
- Windows Updateやセキュリティポリシー変更後も重要機能を確認する。
- 突然の動作不良ではWindowsのイベントログも調査対象にする。
- 原因が分かる前に仮想環境を作り直したり、ライブラリを一括更新したりしない。

セキュリティ機能の一律無効化ではなく、管理者と相談して安定稼働と安全性を両立することを基本方針とする。

## 11. 未解明事項

なぜ今回のタイミングでSACがブロックしたのかは特定できていない。Windows Update、評価状態の変化、信頼性判定の変化などは一般的な調査候補だが、今回それらが発生したという証拠はない。カメラ交換との時間的な一致だけで因果関係を断定してはならない。

## 12. 結論

今回の不具合は、WindowsのSmart App Controlによってtorchvisionの_C_stable.pydがブロックされたことが原因であった。

イベントログで直接的な証拠を確認し、SACの設定変更後にpip、torchvision、NMS演算の登録、アプリ本体の正常動作を確認できた。

今回の最も重要な知見は、**Pythonの実行時エラーであっても、必ずしもPython側に原因があるとは限らない**ということである。

変化点の確認、最小構成での再現、イベントログの調査、対策後の検証という手順を今後の不具合調査にも活用する。

## 参考情報

- [Microsoft サポート：スマート アプリ コントロールとは](https://support.microsoft.com/windows/what-is-smart-app-control)
- [Microsoft Learn：App ControlのイベントID](https://learn.microsoft.com/windows/security/application-security/application-control/app-control-for-business/operations/event-id-explanations)
- [PyTorch：過去のバージョンと対応するインストール方法](https://pytorch.org/get-started/previous-versions/)

本資料は今回のチャットにおける実測結果を中心に整理したもの。参考リンクの現時点での内容・到達性は今回改めて確認していない。
