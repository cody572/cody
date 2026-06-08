# Claude Code 新PC移行手順

作成日: 2026-06-08 / 旧PCユーザー名: `cody`

## このアーカイブに入っているもの

| 中身 | 内容 |
|------|------|
| `CLAUDE.md` | 個人プロファイル・業務ルール（SF書き換えプロトコル等） |
| `.claude/skills/` | カスタムスキル8個（arranging-mtg, bdr-icp, daily, fs-toss-up, lop-scrutiny, mtg-reminder, prep-me, task-gap-detector） |
| `.claude/projects/` | **会話履歴 170セッション全て**（メモリーファイル含む） |
| `.claude/scheduled-tasks/` | 定期実行タスク13個（朝prep, リマインド系等） |
| `.claude/settings*.json` | 設定・権限許可リスト |
| `.claude/plans/` | 保存済みプラン |
| `.claude.json` | MCP接続設定・プロジェクト設定 |

※ telemetry / cache / セッション一時ファイルは移行不要のため除外済み。

## ⚠️ 重要な注意（先に読む）

1. **このアーカイブには認証情報が含まれます**（`.claude.json`, `settings.local.json` にトークン類）。
   メール添付やパブリッククラウド共有は避け、**AirDrop / USB / 暗号化ストレージ**で運ぶこと。
2. **新PCのユーザー名も `cody` だと完璧に引き継げます**。会話履歴は作業ディレクトリ名（`-Users-cody`）で管理されているため、ユーザー名が違うとフォルダ名の読み替えが必要（手順4参照）。
3. **MCPの再認証が必要**な場合あり。Salesforce / Gmail / Notion / Zoom 等のトークンは期限切れ・端末紐付けで、新PCで再ログインを求められることがあります。

## 移行手順（新PC側）

### 1. Claude Code をインストール
公式手順でCLI（またはデスクトップアプリ）をインストールし、一度起動してログイン。

### 2. 一度終了してからアーカイブを展開

```bash
# Claude Code を終了した状態で実行
cd ~
tar -xzf ~/Downloads/claude-backup-2026-06-08.tar.gz
```

これでホーム直下に `CLAUDE.md` と `.claude/` が復元されます。

### 3. 確認

```bash
ls ~/.claude/skills/          # スキル8個
ls ~/.claude/projects/-Users-cody/   # 会話履歴
cat ~/CLAUDE.md | head        # プロファイル
```

### 4. （ユーザー名が `cody` 以外の場合のみ）履歴フォルダ名を変更
新PCのユーザー名を `newname` とすると:

```bash
mv ~/.claude/projects/-Users-cody ~/.claude/projects/-Users-newname
# CLAUDE.md内のパスも置換
sed -i '' 's|/Users/cody|/Users/newname|g' ~/CLAUDE.md
```

### 5. MCP・定期タスクの再有効化
- Claude Code起動後、`/mcp` で各サーバーの接続状態を確認 → 未認証は再ログイン
- 定期タスク（scheduled-tasks）は新PCで再登録が必要な場合あり。`/schedule` で確認

## 移行後チェックリスト
- [ ] `CLAUDE.md` が読み込まれている（業務ルールが効く）
- [ ] スキル8個が `/` で呼び出せる
- [ ] 過去の会話履歴が `--resume` で見える
- [ ] Salesforce / Gmail / Notion MCP が接続済み
- [ ] 定期タスク（朝prep等）が動く
