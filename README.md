# kuu13580

Web とモバイルのアプリを、設計から公開・運用まで一人で作っています。最近は **MCP(AI エージェントとアプリをつなぐ仕組み)と OAuth** まわりが得意です。

本業は Web フロントエンドのチームリーダー兼テクニカル PdM。新卒から Web フロントエンドひと筋で約 3 年(うちチームリーダー 1 年)。要件定義から実装・レビュー、認証の移行プロジェクト(2 段階認証・パスキー)、大規模リファクタリング、チームへの Claude Code の導入までやっています。

## 作ったもの

- **[たびしぇあ](https://tabishare.net)**: 旅程を友人と共有する Web/Android アプリ(共同開発)。公開 MCP サーバーと自前の OAuth 認可サーバーを実装し、Claude のコネクタとして動かしている
- **[FurDrop](https://furdrop.app)**: イベントで撮った写真を、相手の連絡先を知らなくても渡せるサービス(Cloudflare Workers + Hono + D1/R2)
- **[奥付キャプチャー](https://okuduke.kuu13580.com)**: 同人誌の奥付をカメラで読んで一覧・CSV にする PWA(Gemini API、Google Play でも公開)
- **[uweb-cp](https://github.com/kuu13580/uweb-cp)**: Web アプリとチャット AI を構造化データで往復させる TypeScript ライブラリ
- **[Claude Code のプラグイン集](https://github.com/kuu13580/dotfiles)**: コードレビュー・変更の解説などのスキル

## 書いたもの

- [くぅぶろぐ](https://blog.kuu13580.com): 図解 H.265 入門(全 9 回)、Android・WSL・Claude Code の開発環境の記事など
- [自分のWebアプリをClaudeのコネクタにした話(MCP × OAuthでハマったところ)](https://blog.kuu13580.com/entry/mcp-oauth-connector)

## 技術

- TypeScript / Angular(Signals)/ React / Lit / Vitest
- Hono / Cloudflare Workers・D1・R2
- Python / FastAPI / Cloud Run / Firebase
- Android(Kotlin, TWA)
- MCP サーバー・OAuth 2.1(CIMD・PKCE)、Claude Code などの AI エージェント運用
- 動画のコーデック・配信(H.264/H.265, HLS, WebRTC)

## お仕事の相談

副業でお受けしています。

- 得意: MCP サーバーの実装と Claude/ChatGPT への接続、Cloudflare Workers での小〜中規模の Web アプリ、Angular のフロントエンド、Claude Code をチームの開発に組み込む仕組み(スキル・プラグイン・レビューの自動化)
- 稼働: 平日夜と週末、週 10〜15 時間程度。打ち合わせは週 1 回 30 分程度なら平日昼も可
- 連絡先: contact@kuu13580.com、または X([@kuu13580](https://x.com/kuu13580))の DM
