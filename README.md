# agy-tools

Antigravity CLI（`~/.gemini/config`）向けの **カスタム Skills** と **PreToolUse Hooks** を一元管理し、シンボリックリンクによって安全かつ再現可能にセットアップするためのツール集です。

---

## このリポジトリで実現できること

### 1. Skills・Hooks の一括かつ安全なセットアップ
`./setup.sh` を実行するだけで、リポジトリ内で管理しているすべての Skills と Hooks を `~/.gemini/config` 配下へシンボリックリンクとして配置できます。

- **一括配置**: Skills と Hooks をワンコマンドでセットアップ（個別スクリプトでの実行にも対応）
- **安全なリンク管理**: 既存のシンボリックリンクは自動更新し、実体ファイル／ディレクトリが既に存在する場合はデータ保護のため上書きせずスキップします

### 2. 4つのカスタムスキルによるエージェント機能の拡張

| スキル名 | 実現できること |
| :--- | :--- |
| **`sensitive-info-checker`** | Git 管理下のリポジトリ（現在の Working Tree および過去の全コミット履歴）から API キー・秘密鍵・パスワード・個人情報をスキャンし、**先頭4文字＋`****` でマスク済みレポート**をターミナルに出力します。 |
| **`product-manager`** | 実装開始前に開発目標を厳格な PM 視点でレビューします。機能要件・非機能要件・テスト基準の充足度を 0〜100% で評価し、**80% 未満の場合は開発を止めて不足仕様を質問**、80% 以上で要件定義書をまとめて開発を許可します。 |
| **`artifact-maker`** | 複雑な調査結果や設計ドキュメントをターミナルの長文出力にせず、図解を用いた **HTML ファイルとして `.artifacts/` 配下に生成**し、要約のみをターミナルへ通知して標準ブラウザで表示します。 |
| **`eli5`** | 複雑な概念・コード・アーキテクチャ設計・エラー内容を、専門用語を避けて比喩や図解で噛み砕いて解説します。`artifact-maker` と連携してブラウザで閲覧可能な解説ページを出力します。 |

#### `sensitive-info-checker` の主な検出対象
- **API トークン／キー**: AWS、GitHub、Google Cloud / Firebase、Slack、OpenAI / Anthropic、汎用 API キー・アクセストークン
- **シークレット／SSH 秘密鍵**: PEM / OpenSSH 秘密鍵ヘッダ、ハードコードされたシークレットキー・JWT シークレット
- **パスワード**: ハードコードされたパスワード、接続 URI 内の認証情報（`user:password@host`）
- **個人情報 (PII)**: クレジットカード番号（Luhn 検証付き）、マイナンバー（12桁）、日本の電話番号、日本の住所、氏名フィールド、グローバル IPv4 アドレス、ソースコード／設定ファイル内のメールアドレス
- **ノイズ除外**: Git コミットメタデータ（`Author:` / `Committer:`）、コード作者署名（`@author`, `Copyright`, `package.json` の `author` 等）、`.gitconfig` は自動的に除外されます

### 3. `git commit` 実行時の自動機微情報ガード（PreToolUse Hook）
エージェントが `run_command` で `git commit` を実行する直前に、フック（`sensitive-info-git-commit-guard`）が自動で介入し、機微情報の誤コミットを防止します。

- **複合コマンド対応**: `cd /path && git add . && git commit -m "..."` や `git -C /path commit` などのコマンド構文を解析し、対象リポジトリを正確に特定します
- **自動スキャンと承認ゲート**: 対象リポジトリに対して `sensitive-info-checker` のスキャナを自動実行します
  - 問題なし → そのままコミットを許可（`allow`）
  - 機微情報の疑いを検出／エラー発生 → マスク済みレポートを提示してユーザーへ確認を要求（`force_ask`）し、意図しないコミットをブロックします

---

## ディレクトリ構成

```text
agy-tools/
├── setup.sh                              # 全体セットアップのエントリポイント
├── scripts/
│   ├── setup-skills.sh                   # Skills のシンボリックリンク配置
│   ├── setup-hooks.sh                    # Hooks 設定・スクリプトのシンボリックリンク配置
│   └── lib/
│       └── symlink.sh                    # 安全なシンボリックリンク作成共通モジュール
├── hooks/
│   ├── hooks.json                        # PreToolUse Hook 定義（git commit ガード）
│   └── scripts/
│       ├── git_commit_guard.py           # PreToolUse Hook 本体
│       └── command_parser.py             # コマンドラインから git commit 対象を抽出するパーサー
└── skills/
    ├── artifact-maker/SKILL.md           # HTML Artifact 生成スキル
    ├── eli5/SKILL.md                     # 初心者向け図解解説スキル
    ├── product-manager/SKILL.md          # 厳格な要件定義レビュースキル
    └── sensitive-info-checker/
        ├── SKILL.md                      # 機微情報チェックスキル
        └── scripts/                      # スキャナ本体（scan.py, detectors.py 等）
```

---

## セットアップ方法

### 前提条件
- `bash`
- `python3`
- `git`
- Antigravity CLI

### 一括セットアップ
リポジトリのルートで以下を実行します。

```bash
./setup.sh
```

以下のシンボリックリンクが作成（または更新）されます。

| リンク先（配置場所） | リンク元（本リポジトリ内） |
| :--- | :--- |
| `~/.gemini/config/skills/<skill-name>` | `skills/<skill-name>` |
| `~/.gemini/config/hooks.json` | `hooks/hooks.json` |
| `~/.gemini/config/hooks` | `hooks/scripts` |

個別にセットアップしたい場合は、それぞれのスクリプトを実行できます。

```bash
./scripts/setup-skills.sh
./scripts/setup-hooks.sh
```

### 機微情報スキャナの手動実行
`sensitive-info-checker` に同梱のスキャナは CLI から単独で実行することも可能です。

```bash
python3 skills/sensitive-info-checker/scripts/scan.py [対象リポジトリパス]
```

- 終了コード `0`: 機微情報の検出なし
- 終了コード `1`: 機微情報の疑いがある項目を検出
- 終了コード `2`: 対象が Git 管理下でない等の実行エラー
