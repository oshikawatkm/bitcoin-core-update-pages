# Bitcoin Core 構成図の変遷 / How Bitcoin Core's architecture evolved

Bitcoin Core の各リリース（v0.1.0〜32.1、33.0 の予定）で、ノードの構成がどう変わってきたかを1枚の構成図で見られるサイトです。日本語と英語に対応しています。

A single-page site showing how Bitcoin Core's node architecture changed from v0.1.0 to 32.1, plus what is planned for 33.0. Japanese and English.

公開 URL / Site: https://oshikawatkm.github.io/bitcoin-core-update-pages/

## 構成 / Layout

- `site/index.html` — サイト本体（HTML 1ファイル。データも埋め込み）/ the whole site, data embedded
- `.github/workflows/pages.yml` — `main` への push で GitHub Pages に公開 / deploys to GitHub Pages on every push to `main`

## データ / Data

- 版の一覧: bitcoin/bitcoin の Git タグ（rc を除く）/ releases: Git tags of bitcoin/bitcoin, excluding release candidates
- 箱（機能）の導入版・削除版: 各リリースノートなど。出典は各箱の詳細に記載 / introduction and removal versions: release notes and announcements, linked per component
- 修正の記録は現在6件のみ。マイナー版の修正は今後リリースノートから取り込む予定 / only six fixes are recorded so far; minor-release fixes will be imported from release notes
