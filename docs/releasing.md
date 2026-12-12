# リリース

変更履歴は [GitHub Releases](https://github.com/yamat47/japanese_address_parser/releases) に置く。`CHANGELOG.md` は持たない。リリースノートは、前のタグより後にマージされたプルリクエストのタイトルから GitHub が生成する。見出しの分け方は `.github/release.yml` にある。

## プルリクエストのラベル

リリースノートのどの見出しに載るかはラベルで決まる。マージする前に、次のうち1つを付ける。

| ラベル | 見出し | 付ける変更 |
| --- | --- | --- |
| `breaking` | Breaking changes | 利用者がコードや環境を変えないと動かなくなる変更。公開 API の互換が崩れる変更、必要な Ruby のバージョンを上げる変更 |
| `enhancement` | Features | 利用者が新しくできることが増える変更 |
| `bug` | Bug fixes | 誤った動作を直す変更 |
| `documentation` | Documentation | README や `docs/` だけの変更 |
| `dependencies` | Dependencies | 依存の更新。Dependabot が自分で付ける |
| `maintenance` | Other changes | CI、開発用の道具、リファクタリング、テストなど、利用者から見えない変更 |
| `release` | (載らない) | バージョン番号を上げるプルリクエスト |

複数の見出しに当てはまるプルリクエストは、上の行のラベルを付ける。ラベルのないプルリクエストは Other changes に載る。

タイトルはリリースノートの1行になる。何が変わるのかを、そのプルリクエストを開かなくても分かるように書く。

## バージョン番号

[Semantic Versioning](https://semver.org/) に従う。`breaking` のラベルが付いたプルリクエストを含むリリースは major を上げる。

## 手順

1. 前のリリースより後にマージされたプルリクエストに、ラベルが付いていることを確かめる。
2. `lib/japanese_address_parser/version.rb` の `VERSION` を書き換え、`bundle install` を実行する。`Gemfile.lock` はこの gem 自身のバージョンも記録していて、CI はそれと食い違う `Gemfile.lock` では `bundle install` に失敗する。
3. この2ファイルの変更を `chore(release): bump version to X.Y.Z` というタイトルのプルリクエストにし、`release` のラベルを付けてマージする。
4. GitHub で Release を作る。タグは `vX.Y.Z` を新しく作り、対象は `main` にする。「Generate release notes」でノートを生成する。major を上げるリリースでは、利用者が移行のためにすることをノートの先頭に書き足す。
5. Release を公開するとタグが作られ、`.github/workflows/release.yml` が gem をビルドして RubyGems に公開する。公開は Trusted Publishing で行うので、API キーは使わない。
6. [rubygems.org](https://rubygems.org/gems/japanese_address_parser) に新しいバージョンが出たことを確かめる。
