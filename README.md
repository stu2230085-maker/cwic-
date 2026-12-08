# Cold War Iron Curtain (CWIC) 日本語化

Hearts of Iron IV の大型 MOD **Cold War Iron Curtain: A World Divided (CWIC)** の翻訳プロジェクトです。

## フォルダ構成

```text
.
├── descriptor.mod                  # HoI4 MOD 定義ファイル
├── localisation/
│   └── japanese/
│       └── replace/                # 日本語化済みテキスト (*_l_japanese.yml)
├── original/
│   └── english/                    # CWIC 本体の英語原文ファイル（翻訳元リファレンス）
├── .gitattributes
├── .gitignore
└── README.md
```

## 翻訳ステータス

- `localisation/japanese/replace/` に全 **643 ファイル（計 245,693 エントリ / 243,756 ユニークキー）** の日本語化ファイルを配置済みです。
- Steam ワークショップ版 CWIC 本体の英語原文（233,344 ユニークキー）に対するキー網羅率 **100%**、全ファイル **UTF-8 with BOM**・`l_japanese:` ヘッダ・構文チェック通過済みです。
- 今後は実機プレイでの言い回し・固有名詞の校正や、CWIC 本体のアップデートに伴う差分翻訳を Pull Request ベースで進めていきます。

## 新しいファイルの翻訳・校正手順

1. `original/english/` に原文 `*_l_english.yml` があります（差分比較・原文確認用）。
2. `localisation/japanese/replace/` 内の対応する `*_l_japanese.yml` を編集して校正します。
3. 未翻訳の新規ファイルが本体に追加された場合は、`localisation/japanese/replace/` にコピーし、ファイル名を **`*_l_japanese.yml`**、1行目を **`l_japanese:`** に変更して翻訳し、**UTF-8 with BOM** で保存してください。

## 翻訳・編集時の注意点（重要）

1. **文字コードは必ず `UTF-8 with BOM` (BOM付きUTF-8) で保存してください。**
   - BOM なしの UTF-8 や Shift-JIS で保存すると、HoI4 側で読み込まれない・文字化けする原因になります。
2. **先頭行は `l_japanese:` にしてください。**
3. **制御文字や変数を壊さないようにしてください。**
   - 例: `§Y...§!`（色指定）、`\n`（改行）、`[Root.GetName]`（動的変数）など。
   - ダブルクォーテーション `"` を文中で使う場合は `\"` とエスケープしてください。

## 開発の進め方！

1. リポジトリをクローンする:
   ```bash
   git clone https://github.com/stu2230085-maker/cwic-.git
   ```
2. 作業用ブランチを作成する（担当ファイル名などを付けると分かりやすいです）:
   ```bash
   git checkout -b translate/usa-events
   ```
3. `localisation/japanese/replace/` 内の `.yml` ファイルを編集・追加してコミットする。
4. GitHub にプッシュして **Pull Request (PR)** を作成し、レビュー後に `main` へマージする。

## HoI4 での動作確認手順

1. Paradox ランチャーの「すべてのインストール済みMOD」→「MODをアップロード」→「MODを作成」から空のMODを作成するか、以下のフォルダにこのリポジトリを配置します:
   - `Documents/Paradox Interactive/Hearts of Iron IV/mod/cwic-japanese/`
2. `Documents/Paradox Interactive/Hearts of Iron IV/mod/cwic-japanese.mod` を作成し、`descriptor.mod` の内容に加えて `path="mod/cwic-japanese"` を追記
3. ランチャーで **Cold War Iron Curtain: A World Divided** と本日本語化MODの両方を有効にして起動すればいい
