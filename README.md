# KV_EIP_TOOLS-release

KV_EIP_TOOLS の配布用リポジトリ（アプリのアップデート用ファイルとマニュアルだけ。ソースコードは入っていない）。

*KV_EIP_TOOLS release files and manuals only (no source code).*

## 免責事項

**このアプリは自己責任で使うこと。** 使用によって生じた設備の故障・事故・けが・製品の不良・データの消失などの損害について、作成者は責任を負わない。

*Use this app at your own risk. The author is not liable for any damage, accident, injury, defect or data loss resulting from its use.*

## このアプリについて

PLC にネットワークで接続して、デバイスの読み書きやスマホからの操作を行う Windows 用アプリ。メーカーごとに exe を分けている。

| exe | 対応する PLC | 通信方式 | できること |
|---|---|---|---|
| `KV_EIP_TOOLS.exe` | キーエンス KV-8000 / KV-7500 / KV-nano(+KV-NC1EP) / KV-X520 | EtherNet/IP・上位リンク | ビットON/OFF・タッチパネル・カメラ検知 |
| `MELSEC_TOOLS.exe` | 三菱 iQ-R / Q・L / iQ-F（FX5） | MCプロトコル | ビットON/OFF・タッチパネル |
| `OMRON_TOOLS.exe` | オムロン CS・CJ / CP / NJ・NX | FINS/TCP | ビットON/OFF・タッチパネル |

- 三菱用・オムロン用は実機で未確認。
- 動かすには .NET 8 デスクトップ ランタイム（Windows 用）が必要。

## ⚠ 安全上のご注意

**非常時は、必ず設備側の非常停止スイッチを優先して使うこと。** アプリの「非常停止」ボタンは、設備側の非常停止（安全回路）の代わりにならない。

*In an emergency, always use the equipment's emergency stop switch first. The "Emergency stop" button in the app does not replace it.*

1. 操作と表示には遅れがある。通信の途切れや PC の停止などのときは、どのボタンも効かない。
2. 「押している間ON」は、離してもすぐに止まらないことがある。
3. 機械の安全は、ラダーのインターロックなど PLC と設備側で確保する。
4. 設備が見えて、設備側の非常停止をすぐ押せる場所で操作する。
5. 初めて使うときや設定を変えたときは、機械が動かないビットで確かめてから使う。

## アップデートのしかた

アプリの「アップデート・マニュアル」欄から更新する（キーエンス用は「カメラ検知」タブ、三菱用・オムロン用は「ツール」タブ）。マニュアルも一緒に届き、同じ欄の「マニュアルを開く」で開ける。

[Releases](https://github.com/KVEIPTOOLS/KV_EIP_TOOLS-release/releases) のファイルはアプリが読み込むためのもので、手でダウンロードしても使えない。更新内容の一覧もここにある。

## 作成

[Claude Code](https://claude.com/claude-code)（Anthropic の AI ツール）を使って作成。Anthropic や PLC の各メーカーの公式アプリではない。
