# うみちゃんの書き物置き場

ゲームや技術に関する記事を置いているブログリポジトリです。ゲームデザイン、ゲーム史、AI、サウンド、操作インターフェイス、オンライン技術、ビジネス、法務・規制など、ゲームを作る人・考える人向けの調査記事をまとめています。

記事の一覧は [こちら](https://umichang.github.io/blog/) を参照してください。

## 公開

このブログは GitHub Pages で公開しています。

リポジトリに変更を push すると、GitHub Pages によって HTML が自動生成されます。

## ローカルでの検証

このリポジトリは `.ruby-version` で Ruby 3.3.4 を指定し、`Gemfile` で GitHub Pages と同じ Jekyll 3.10 系を固定している。初回のみ、リポジトリ直下で次を実行する。

```sh
bundle install
```

HTML生成だけを確認する場合は、次を実行する。

```sh
bundle exec jekyll build
```

ブラウザで確認する場合は、次を実行して `http://127.0.0.1:4000/` を開く。

```sh
bundle exec jekyll serve
```

## おすすめ記事投稿の管理

Notionで日々のおすすめ記事投稿と過去のX投稿を管理する手順は、[おすすめ記事投稿台帳](docs/recommendation-posts.md)を参照してください。

記事を `index.md` へ新着掲載する `scripts/update-recent-articles.rb` は、成功後にNotion記事台帳も同期します。Notionトークンは `~/.config/umichang-blog/notion.env` から読み込みます。

サイトのレイアウトとスタイルはリポジトリ内の `_layouts/` と `assets/` で管理しているため、依存Gemの導入後はHTML生成時にリモートテーマの取得やネットワーク接続を必要としない。Bundlerが作る `vendor/bundle/` とJekyllの出力先 `_site/` はGit管理しない。

## アクセス解析の有効化

計測タグは、識別子が設定されるまで公開サイトに出力されない。Cloudflare Web Analytics と Google Search Console を有効にする場合は、`_config.yaml` の次の値を設定して公開する。

```yaml
analytics:
  cloudflare_web_analytics_token: "Cloudflare が発行した token"
  google_search_console_verification: "Google が発行した verification content"
  started_on: "公開日（YYYY-MM-DD）"
```

Cloudflare の token は Web Analytics でホスト名 `umichang.github.io` を追加して取得する。Google Search Console は URL プレフィックス `https://umichang.github.io/blog/` を追加し、HTML タグ方式で取得した `content` の値のみを設定する。設定後は公開ページの HTML でタグが各 1 回だけ出力されることを確認する。

## ライセンス

このリポジトリでは、文章とコードでライセンスを分けています。個別に注記がある場合は、その注記に従います。

| 対象 | ライセンス | 全文 |
| --- | --- | --- |
| 記事などの文書と、自作の図表・画像 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ja) | [LICENSE-CC-BY-4.0.txt](LICENSE-CC-BY-4.0.txt) |
| コード（`apps/` のミニWebアプリ、`scripts/`、`test/`、`assets/`、`_layouts/`、`_includes/` など）と、記事の中のコード例 | MIT License | [LICENSE](LICENSE) |

次のものは、上のどちらのライセンスの対象にも含みません。

- 引用した画像と文章、埋め込んだ動画・投稿・音源（権利はそれぞれの権利者にあります）
- 第三者が提供する素材（ナビゲーションの背景画像など）

文書を利用するときは、著作者名（Kai Kuchiki）、記事のタイトルとURL、CC BY 4.0 で提供されていること、変更した場合はその旨を表示してください。

文書のライセンスは、2026年12月29日に MIT License から CC BY 4.0 へ変更しました。変更より前に MIT License で入手した版は、引き続き MIT License で利用できます。
