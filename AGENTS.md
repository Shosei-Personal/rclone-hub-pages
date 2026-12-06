<!-- Codex・VS Code Copilot・Zed など向け。内容は CLAUDE.md と同じ。変えるときは両方そろえる -->
# rclone-hub-pages

サブPC のバックアップ用 rclone（Google OAuth アプリ rclone-hub）のホームページとプライバシーポリシー

| 項目 | 内容 |
|---|---|
| 区分 | **個人**（個人開発） |
| GitHub | `Shosei-Personal/rclone-hub-pages`（**public**。GitHub Pages で公開） |
| 作成日 | 2026-12-06 |
| 技術構成 | 静的な HTML 2 枚（`index.html`・`privacy.html`）。GitHub Pages（main ブランチのルート） |
| 公開 URL | https://shosei-personal.github.io/rclone-hub-pages/ |

## 目的
Google Cloud の OAuth アプリ（プロジェクト rclone-hub）を「外部・本番環境」にするには、同意画面にホームページとプライバシーポリシーの URL が必要。そのためだけのページ。

## よく使うコマンド
```powershell
git push                                                   # 反映（GitHub Pages が数分で更新）
gh api repos/Shosei-Personal/rclone-hub-pages/pages        # Pages の状態
```

## AI が作業するときのルール
- **公開リポジトリ**。名前・メールアドレス・住所・勤務先・事業や顧客の情報・サーバーの IP やホスト名を、ページ・コード・コミットに入れない。
- 秘密の値（client_secret・トークン・パスワード）は絶対に置かない。
- コミットは GitHub の noreply アドレスで行う（このリポジトリのローカル設定に入れてある）。
- コミットメッセージは日本語で、1行目に「何を・なぜ」を書く。
- 作業の区切りごとに、開発ログと日報を残す（このマシンの共通ルール §5。Claude Code は `/devlog`）。

## ディレクトリ
| パス | 用途 |
|---|---|
| `index.html` | ホームページ（アプリの説明） |
| `privacy.html` | プライバシーポリシー |
| `docs/` | 手順書（必要になったら） |
