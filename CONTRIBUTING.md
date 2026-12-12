# 開発に参加する

## 準備

Ruby 3.3 以降が必要です。依存する gem は次のコマンドで入ります。

```bash
bin/setup
```

## 変更を確かめる

| コマンド | 確かめること |
| --- | --- |
| `bundle exec rspec` | テスト |
| `bundle exec rubocop` | コードの書き方 |
| `bundle exec steep check` | 型 |

CI は、この3つをプルリクエストごとに実行します。

テストの多くは、住所データの配信 API (`japanese-addresses-v2.geoloniamaps.com`) に実際に要求を送ります。実行にはネットワークが必要です。配信データが更新されると、コードを変えていなくても失敗することがあります。理由は [docs/architecture.md](docs/architecture.md) の「テスト」にあります。

## コードを変える前に

`lib/` のファイルの多くは、JavaScript のライブラリ [@geolonia/normalize-japanese-addresses](https://github.com/geolonia/normalize-japanese-addresses) を1ファイルずつ Ruby に写したものです。先頭に `Port of:` と書かれたファイルがそれに当たります。これらのファイルは、読みやすくするための書き換えをしません。上流と同じ結果を返し続けるためです。

| ドキュメント | 書いてあること |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | 設計の方針、コードの構成、データの取得とキャッシュ、テストの考え方 |
| [docs/upstream.md](docs/upstream.md) | 移植のルール、上流の新しいバージョンを取り込む手順、上流とのファイルの対応 |
| [docs/releasing.md](docs/releasing.md) | ラベルの付け方、バージョン番号、リリースの手順 |

## プルリクエスト

タイトルは、そのままリリースノートの1行になります。何が変わるのかを、プルリクエストを開かなくても分かるように書いてください。対応する issue があれば、本文の `Closes #` に番号を書きます。
