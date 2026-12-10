[简体中文](README.md) | [English](README.en.md) | **日本語**

# Codex スイッチャー（スタンドアロン EXE 版）

> **オープンソースについて**：リポジトリのルートは**改良後の開発ソース**です（60 回の品質改良：設定書き換えの堅牢性、
> ゲートウェイのプロセス管理、COM リソースのライフサイクル、クロスプラットフォームでのフォールバックなど）。`release/` には過去のリリースのアーカイブ
> （`2026.10.24` のパッケージとチェックサム一覧）を残しています。ソースの変更は、下の説明どおり PyInstaller で再パッケージしてはじめて EXE に反映されます。
> `config/runtime.json` の `python` 欄は既定で空で、プログラムが PC 上のインタープリタを自動で見つけます。

> **注意：** 画面は現在 **中国語** です。

これまでの「デスクトップショートカット → pythonw.exe で .py スクリプトを実行」という起動方法を、**ダブルクリックですぐ使える**
スタンドアロンの実行ファイルに変えました。デスクトップにはショートカットが 1 つだけ残り、右クリック → ファイルの場所を開く で
`I:\CodexSwitcher\CodexSwitcher.exe` に直接たどり着きます。

---

## クイックスタート

1. デスクトップの「Codex 切换器」（Codex スイッチャー）をダブルクリック。
2. プロバイダー（公式アカウント / 端硯 API キー / DeepSeek）を選ぶ → モデルを選ぶ →「应用并重启 Codex」（適用して Codex を再起動）。

設定の書き込み先は従来どおり `C:\Users\<あなた>\.codex\config.toml`、バックアップも従来どおり
`C:\Users\<あなた>\.codex\backups\` なので、**以前のスイッチャーの動作・状態・キーは何も変わりません**。

---

## フォルダ構成

```
I:\CodexSwitcher\
├── CodexSwitcher.exe          本体（単一ファイル、12 MB、Python ランタイム + tkinter を内蔵）
├── assets\
│   ├── icon.ico               複数サイズのアイコン（16/24/32/48/64/128/256）
│   ├── icon-16.png ... icon-512.png
│   ├── preview-sizes.png      サイズ一覧（ダーク / ライトの 2 版）
│   ├── preview-desktop.png    デスクトップでの実寸シミュレーション
│   └── evolution.png          20 回の改良の変遷図
├── config\
│   └── runtime.json           実行環境の設定（ゲートウェイが使う Python のパス）
├── src\                       ソース（変更可。変更後は再パッケージ）
│   ├── codex_switcher.py      画面
│   ├── codex_switch_core.py   切り替えロジック / 設定の書き換え / ゲートウェイ制御
│   └── shell_link.py          ctypes 版 IShellLink（.lnk を生成）
├── tools\
│   ├── make_icon.py           アイコンの描画（20 回分のパラメータをすべて含む）
│   └── install_shortcut.py    デスクトップショートカットの再作成
├── docs\
│   └── 图标迭代记录.md         アイコン改良の記録（中国語）
└── build\
    ├── CodexSwitcher.spec     PyInstaller の設定
    ├── version_info.txt       EXE のバージョン情報
    └── backup\                古いショートカットのバックアップ
```

---

## 「依存関係」について（重要）

| 部分 | PC 上の Python に依存するか |
|---|---|
| メイン画面（プロバイダー選択 / モデル選択 / 設定の書き込み / Codex の再起動） | **依存しない**。Python ランタイムは EXE に同梱 |
| 端硯 API キーモードのバックグラウンドゲートウェイ（`gateway.py`） | **必要**。PC に Python 3 が 1 つ必要 |

理由：端硯モードのローカルゲートウェイ `C:\Users\<あなた>\.codex\intern-gateway\gateway.py` は
常駐する独立した HTTP プロセスで、もともと「本体 + ゲートウェイスクリプト」の 2 プロセス構成です。ソーススクリプトへの依存ではなく、
この機能そのものの構成部品です。

プログラムは次の順にこの Python を探し、見つかればそれを使います。**手動で設定する必要はありません**：

1. 環境変数 `CODEX_SWITCHER_PYTHON`
2. `config\runtime.json` の `python` 欄
3. 元のインタープリタ / PATH 上の `pythonw.exe`
4. `C:\`、`C:\Program Files`、`%LOCALAPPDATA%\Programs\Python` の下の `Python3*`

どれも見つからない場合は、端硯モードだけが「ゲートウェイの起動に失敗」と表示します（理由は `gateway.err.log` に書き込みます）。
**余分なスイッチャーのウィンドウを起動することは決してありません**——「EXE 自身をインタープリタと誤認する」ことによる再帰起動の問題は修正済みです。
公式アカウントと DeepSeek のモードは通常どおり使えます。

---

## よくある質問

**Q：ダブルクリックしてからウィンドウが出るまで 1〜2 秒かかる？**
A：単一ファイルの EXE は起動のたびに内蔵ランタイムを `%TEMP%` に展開します（約 25 MB）。これは onefile
モードの通常のコストです。すぐに開きたい場合はフォルダモードで再パッケージしてください（下記）。

**Q：ウイルス対策ソフトが警告 / ブロックする？**
A：PyInstaller でパッケージした未署名の EXE はヒューリスティックで誤検出されがちです。信頼済みに追加してください。プログラムがデータをアップロードすることは
ありません（端硯モードだけが `discovery-api.intern-ai.org.cn` に接続します）。

**Q：デスクトップのアイコンが古いまま？**
A：Windows のアイコンキャッシュです。
`python tools/install_shortcut.py` を一度実行する（ショートカットを作り直してキャッシュを更新します）か、
タスクマネージャーで「エクスプローラー」を再起動してください。

**Q：Python のインストール場所を変えた？**
A：`config\runtime.json` の `python` 欄を変更するか、その欄を消して自動検索させてください。

---

## 再パッケージ

```bash
# 1) tkinter 付きの Python 3.12 venv を用意
python -m venv venv
venv\Scripts\pip install pyinstaller pillow

# 2) パッケージ化
venv\Scripts\pyinstaller --noconfirm --onefile --windowed ^
  --name CodexSwitcher ^
  --icon "I:\CodexSwitcher\assets\icon.ico" ^
  --add-data "I:\CodexSwitcher\assets\icon.ico;assets" ^
  --version-file "I:\CodexSwitcher\build\version_info.txt" ^
  --distpath "I:\CodexSwitcher" ^
  --workpath "I:\CodexSwitcher\build\work" ^
  --specpath "I:\CodexSwitcher\build" ^
  "I:\CodexSwitcher\src\codex_switcher.py"

# 3) ショートカットを作り直す
venv\Scripts\python tools\install_shortcut.py

# 4) アイコンを作り直す（任意）
venv\Scripts\python tools\make_icon.py assets
```

> すぐに開きたい場合は `--onefile` を `--onedir` に変えると、成果物が `CodexSwitcher\` フォルダになります
> （EXE はフォルダのルート）。フォルダごと I ドライブの同じ場所に置けば OK です。

---

## 元の版からのコード変更

3 か所だけで、すべて「EXE にパッケージ化する」ためのものです：

1. `codex_switcher.py`
   - `HERE` を `sys.executable` から求めるように変更（パッケージ後は `__file__` が一時展開フォルダを指すため）
   - `resource_path()` を追加：アイコンを EXE と同じフォルダ → `assets\` → 内蔵コピーの順に探す
   - `main()` で `AppUserModelID` を設定し、タスクバーが Python ではなく本プログラムのアイコンを使うようにした
2. `codex_switch_core.py`
   - `_pythonw()` を複数経路で探す `_pick_python()` に書き直し（そうしないとパッケージ後は `sys.executable`
     が本 EXE になり、自分自身を再帰起動してしまう）
   - `reset_gateway_state()` 内の `sys.executable` → `_python()`
3. `config\runtime.json` を追加

業務ロジックの本体（モード定義、config.toml の書き換え、Codex の再起動）は変更していません。ゲートウェイのサブプロセスの起動方法、
認証情報の読み取り、ヘルスチェック、画面のイベントポンプは堅牢性を強化しています（詳しくはルートの「20 轮迭代记录.md」（中国語）を参照）。

## ライセンス

AGPL-3.0。[LICENSE](LICENSE) を参照してください。
