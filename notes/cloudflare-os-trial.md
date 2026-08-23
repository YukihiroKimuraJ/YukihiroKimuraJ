# Cloudflare OS をローカルで試した (2026-08-23)

2026年8月5日にCloudflareがオープンソース化(Apache 2.0)した「Cloudflare OS」を、実際にローカルで起動して触ってみたメモ。

- リポジトリ: https://github.com/cloudflare/cloudflare-os
- 公式ブログ: https://blog.cloudflare.com/cloudflare-os/
- デプロイ用スターター: https://github.com/cloudflare/cloudflare-os-starter

## Cloudflare OSとは

名前は「OS」だがLinuxやWindowsのようなカーネルではなく、**Cloudflare Workers上に構築されたAIエージェント・ワークスペース**。Cloudflare社内では2026年5月から全社員に配布され、エンジニア以外も日常的に使っているとのこと。今回公開されたのはv2(フルリライト版)で、公式に「early access」扱い。

中核となる概念は3つ:

| 概念 | 内容 | OSアナロジー |
|---|---|---|
| **Gadget** | ユーザーごとにプライベートなインスタンスが立つ小型アプリ。SaaSと違い自分専用のコピーが Durable Object + Dynamic Worker のサンドボックスで動く。AIに頼んで機能追加も自由 | プロセス |
| **Gatekeeper** | 外部サービス(GitHub/Google/Slack等)へのアクセスを仲介するWorker。ケーパビリティベースで、エージェントが読んだもの・やったことを全部ログに残す | デバイスドライバ |
| **Blueprint** | Gadgetのコードをテンプレートとして共有する仕組み | 実行ファイル |

セキュリティ設計が面白い:

- **デフォルトでアクセスゼロ**。MCPのように接続済みサービスへ常時アクセスできるのではなく、リソース(リポジトリ、ドキュメント等)を都度「紹介 (introduce)」する方式。
- **非同期human-in-the-loop**。承認が必要な操作をGatekeeperがローカルでシミュレートしてエージェントを先に進ませ、人間は後からまとめて承認/却下できる。「エージェントが承認待ちで止まってた」問題への回答。`--dangerously-skip-permissions` に流れる人間の習性への対策として理にかなっている。
- Gadgetのサーバー側は外部ネットワーク遮断のDynamic Worker、クライアント側はsandboxed iframe + CSPで隔離。

## 実際に動かした手順(検証済み)

Cloudflareアカウント不要のローカルモードで起動した。検証環境: Linuxコンテナ、Node.js 22.22.2、pnpm 11.17.0(リポジトリが `packageManager` でピン留めしているバージョン)。

```bash
git clone --depth 1 https://github.com/cloudflare/cloudflare-os.git
cd cloudflare-os
pnpm install   # 手元では約19秒
pnpm run-local # → http://localhost:8787
```

`pnpm run-local` は初回に全パッケージ(workshop-backend/frontend + 14個のgatekeeper)をviteでビルドしてから、`wrangler dev` で **workerd**(Workers ランタイムのOSS版)上に全スタックを起動する。初回はビルドで数分待つ。データは `.wrangler/` ディレクトリに保存される。

起動後の流れ:

1. ユーザー名+パスワードでローカルアカウント作成(完全オフラインで動く)
2. オンボーディング: プロフィール → モデル設定(BYOK)→ サービス接続(全部スキップ可)
3. ホーム画面へ。「What are we working on?」のプロンプトボックスが入口

![ホーム画面](images/cloudflare-os/home.png)

ナビゲーションは Home / Workspaces / Blueprints / Outputs / Explore。Exploreには公式Blueprint(Workspace Docs / Slides / Sheets)が並んでいて、ここからワークスペースを作るか、エージェントにゼロからアプリを作らせる。

![Explore画面](images/cloudflare-os/explore.png)

## モデルはBYOK(Bring Your Own Key)

UIから各プロバイダのAPIキーを登録する方式。選択肢は:

- **Cloudflare Workers AI**: Kimi K2.7 Code, GLM 5.2
- **Anthropic**: Claude Opus 5, Claude Sonnet 5, Claude Haiku 4.5
- **OpenAI**: GPT 5.6 Sol / Luna / Terra
- **Google**: Gemini 3.6 Flash
- **Ollama**(セルフホスト)

![モデル選択](images/cloudflare-os/model-picker.png)

内部的には [Pi](https://pi.dev/) の `pi-agent-core` で全プロバイダを抽象化している。エージェントは [Code Mode](https://blog.cloudflare.com/code-mode/) 方式(ツール呼び出しの代わりにコード片を書いて即実行)。

今回の検証環境にはAPIキーを置いていないので、エージェントにGadgetを作らせるところまでは未検証。UIとローカルスタックの起動確認まで。

## 気づいたこと

- 起動は本当に `pnpm run-local` 一発。Cloudflareアカウントもモックも不要で、workerdが全部ローカルで動く。この体験は良い。
- プロキシ経由の環境だとwranglerのアップデートチェックが `Request was cancelled` を吐くが、起動には影響なし。
- SRE視点では **Gatekeeperの監査ログ**(エージェントが読んだデータ・実行したアクションを全記録)と、ケーパビリティベースのアクセス制御が本命。エージェントに社内システムを触らせる際の「誰が何を読んだか」問題への構造的な回答になっている。監査ログ設計をやっている身としては、このアプローチは追いかける価値がある。
- 「会社ごとにforkして "Your Company OS" にする」のが想定された使い方。外部コントリビューションは現状ほぼ受け付けていない(typo修正PRも不可)。

## 本番デプロイの選択肢

1. **お手軽**: https://os.cloudflare.app/deploy のガイド付きフローで自分のCloudflareアカウントへ
2. **カスタマイズ版**: [cloudflare-os-starter](https://github.com/cloudflare/cloudflare-os-starter) を使う
   - 要件: Node 24.19+, pnpm 11.17, Cloudflareアカウント(Workers, KV, R2, Browser Rendering, Dynamic Worker Loaders, Workers AI, AI Gateway)+ 公開ホスト名用のゾーン
   - `wrangler login` → `deployment.jsonc` にアカウントID/ホスト名/管理者メール等を設定 → `pnpm check` → `pnpm deploy`(Worker 6個がデプロイされる)
   - サインインはCloudflare Access連携
3. **セルフホスト**: workerd単体で自前サーバーに載せる方法は「COMING SOON」(ドキュメント整備中)

## 参考リンク

- [Cloudflare OS: an open platform for agents, apps, and work](https://blog.cloudflare.com/cloudflare-os/)
- [How we're rethinking work at Cloudflare with Cloudflare OS](https://blog.cloudflare.com/how-we-use-ai-with-cloudflare-os/)
- [プレスリリース](https://www.cloudflare.com/press/press-releases/2026/cloudflare-os-is-the-first-ai-workspace-built-around-how-companies-actually-work/)
- [Hacker Newsのスレッド](https://news.ycombinator.com/item?id=49182996)
