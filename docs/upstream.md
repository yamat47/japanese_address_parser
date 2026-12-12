# 上流への追従

この gem の正規化は、[@geolonia/normalize-japanese-addresses](https://github.com/geolonia/normalize-japanese-addresses) を1ファイルずつ Ruby に写したものである。上流が新しいバージョンを出したら、その差分を同じやり方で写す。このドキュメントには、写すときのルール、手順、ファイルの対応を書く。全体の設計は [architecture.md](architecture.md) にある。

## 追従しているバージョン

| 対象 | どこに書いてあるか |
| --- | --- |
| `@geolonia/normalize-japanese-addresses` のバージョンとコミット | `lib/japanese_address_parser/upstream.rb` の `UPSTREAM_VERSION` と `UPSTREAM_COMMIT_SHA` |
| データの型の移植元である `@geolonia/japanese-addresses-v2` のバージョンとコミット | `lib/japanese_address_parser/data/` の各ファイルの先頭 |
| 漢数字の変換の移植元である `@geolonia/japanese-numeral` のバージョンとコミット | `lib/japanese_address_parser/japanese_numeral.rb` の先頭 |

移植したファイルは、先頭に移植元の URL をコミットの SHA 付きで書く。

```ruby
# Port of: https://github.com/geolonia/normalize-japanese-addresses/blob/<sha>/src/lib/kan2num.ts
# Upstream: @geolonia/normalize-japanese-addresses v<version>
```

配信データ (`japanese-addresses-v2.geoloniamaps.com`) は実行時に取得するので、データの更新に追従する作業はない。

## 移植のルール

コードのコメントは、このルールの番号を「移植ルール4」のように参照する。番号は変えない。

1. 正規表現は文字列のまま写す。Ruby らしく書き換えない。JavaScript の `replace` を続けて呼ぶ箇所は、順序も変えない。
2. 上流のロジックを直さない。TODO のコメントや、誤りに見える動作もそのまま写す。上流と結果が分かれたら、テストで見つけて1件ずつ判断する。
3. 移植したファイルの先頭に、移植元の URL を SHA 付きで書く。
4. JavaScript と Ruby で動作が分かれる箇所は、文字列を写すことよりも、動作が同じになることを優先する。正規表現エンジンの違い (`\d` が Unicode の数字に一致するか、名前付きグループ、フラグ、サロゲートペア) と、オブジェクトモデルの違いがこれに当たる。見つけた違いは、Ruby 独自のテストとして残す。
5. ファイルと関数の分け方は上流に合わせる。対応はこのドキュメントの表にある。
6. アンカーは意味で訳す。JavaScript の `^` と `$` は、`m` フラグがなければ文字列の先頭と末尾を指す。Ruby の `^` と `$` は行頭と行末を指すので、`\A` と `\z` に置き換える。ルール1の例外で、ルール4による。

ルール1の例外にしている箇所が1つある。`Fetcher` の `User-Agent` は上流の文字列を写さず、この gem を名乗る。理由はそのコメントと [architecture.md](architecture.md) にある。

## 新しいバージョンを取り込む

`.github/workflows/upstream-check.yml` が週に1回、npm にある最新のバージョンを `UPSTREAM_VERSION` と比べる。違っていれば、取り込みのための issue を作る。

取り込みは次の順に進める。

1. 追従中のコミットと新しいバージョンのコミットの差分を読み、変わったファイルを下の表で Ruby のファイルに引き当てる。
2. 差分を、上のルールに従って Ruby に写す。
3. 上流のテストが足されたり変わったりしていれば、それも写す。
4. 上流の `package.json` で `@geolonia/japanese-numeral` と `@geolonia/japanese-addresses-v2` のバージョンを見る。移植したファイルの先頭にあるバージョンから上がっていれば、そのパッケージの差分も同じように写す。
5. 変えたファイルの先頭にある移植元の URL を、新しい SHA にする。
6. `UPSTREAM_VERSION` と `UPSTREAM_COMMIT_SHA` を新しい値にする。
7. `bundle exec rspec`、`bundle exec rubocop`、`bundle exec steep check` を通す。

## 上流のコードを読む

上流のリポジトリは手元に置かない。GitHub の API から読む。

```bash
SHA="$(ruby -Ilib -rjapanese_address_parser/upstream -e 'print JapaneseAddressParser::UPSTREAM_COMMIT_SHA')"

# 1ファイルを読む
gh api "repos/geolonia/normalize-japanese-addresses/contents/src/lib/kan2num.ts?ref=$SHA" --jq '.content' | base64 -d

# src のファイルの一覧
gh api "repos/geolonia/normalize-japanese-addresses/git/trees/$SHA?recursive=1" --jq '.tree[].path' | grep '^src/'

# 2つのコミットの間で変わったファイル
gh api "repos/geolonia/normalize-japanese-addresses/compare/$SHA...<新しい SHA>" --jq '.files[].filename'

# データの型とヘルパ
gh api "repos/geolonia/japanese-addresses-v2/contents/src/data.ts" --jq '.content' | base64 -d
```

配信されているデータそのものは `curl` で見られる。

```bash
BASE="https://japanese-addresses-v2.geoloniamaps.com/api/ja"
curl -s "$BASE.json"                              # 全都道府県と市区町村
curl -s "$BASE/東京都/渋谷区.json"                 # 町字
curl -sr 0-200 "$BASE/東京都/渋谷区-住居表示.txt"   # 住居表示の先頭 201 バイト
```

## ファイルの対応

### 正規化

上流の `src/` と、`lib/japanese_address_parser/` の下のファイルの対応である。

| 上流 | Ruby | 上流が公開している主な関数や型 |
| --- | --- | --- |
| `src/normalize.ts` | `normalize.rb` | `normalize`, `normalizeTownName`, `normalizeAddrPart` |
| `src/config.ts` | `config.rb` | `currentConfig`, `defaultEndpoint` |
| `src/types.ts` | `normalize_result.rb`, `normalize_result_point.rb` | `NormalizeResult`, `NormalizeResultPoint`, `NormalizeResultMetadata`, `prefectureToResultPoint` などの変換, `upgradePoint` |
| `src/main-node.ts` | `fetcher.rb` | `requestHandlers`, `fetchOrReadFile` |
| `src/lib/cacheRegexes.ts` | `cache_regexes.rb` | `getPrefectures`, `getPrefectureRegexPatterns`, `getCityRegexPatterns`, `getTownRegexPatterns`, `getSameNamedPrefectureCityRegexPatterns`, `getTowns`, `getRsdt`, `getChiban` |
| `src/lib/dict.ts` | `dict.rb` | `toRegexPattern` |
| `src/lib/kan2num.ts` | `kan2num.rb` | `kan2num` |
| `src/lib/zen2han.ts` | `zen2han.rb` | `zen2han` |
| `src/lib/patchAddr.ts` | `patch_addr.rb` | `patchAddr` |
| `src/lib/normalizeHelpers.ts` | `normalize_helpers.rb` | `prenormalize` |
| `src/lib/utils.ts` | `utils.rb` | `removeCitiesFromPrefecture`, `removeExtraFromMachiAza` |
| `src/lib/dictionaries/convert.ts` | `dictionaries/convert.rb` | `convert` |
| `src/lib/dictionaries/dictionary.ts` | `dictionaries/dictionary.rb` | `dictionary` |
| `src/lib/dictionaries/jisDai2.ts` | `dictionaries/jis_dai2.rb` | `jisDai2Dictionary` |
| npm パッケージ `@geolonia/japanese-numeral` | `japanese_numeral.rb` | `kanji2number`, `findKanjiNumbers`, `number2kanji` |
| `src/main.ts`, `src/cli.ts` | なし | ブラウザ用の入口と CLI。Ruby には要らない |

### データの型

`@geolonia/japanese-addresses-v2` の `src/data.ts` と、`lib/japanese_address_parser/data/` の対応である。どれも `Data.define` で作った値オブジェクトで、`from_json` は Ruby 独自である。

| 上流の型 | Ruby | 上流のヘルパと、Ruby でのメソッド |
| --- | --- | --- |
| `SinglePrefecture` | `SinglePrefecture` | `prefectureName` は `prefecture_name` |
| `SingleCity` | `SingleCity` | `cityName` は `city_name`。郡、市区町村、政令区をつなげる |
| `SingleMachiAza` | `SingleMachiAza` | `machiAzaName` は `machi_aza_name`。大字、丁目、小字をつなげる |
| `SingleRsdt` | `SingleRsdt` | `rsdtToString` は `rsdt_to_string` |
| `SingleChiban` | `SingleChiban` | `chibanToString` は `chiban_to_string` |
| `PrefectureApi`, `MachiAzaApi` | `PrefectureApi`, `MachiAzaApi`, `ApiMeta` | `meta.updated` と `data` を持つ応答の全体 |

`rsdtToString` と `chibanToString` は、上流では `filter(Boolean)` で空の要素を落とす。JavaScript では空文字列も落ちるので、Ruby でも `nil` と空文字列の両方を落とす。

### 公開 API

上流の `NormalizeResult` と、Ruby が利用者に返す `Address` の対応である。この層は移植ではなく Ruby 独自である。

| 上流の `NormalizeResult` | Ruby の `Address` |
| --- | --- |
| `pref` (文字列) | `prefecture` (`Prefecture`) |
| `city` (文字列) | `city` (`City`) |
| `town` (文字列) | `town` (`Town`) |
| `addr` | `addr` |
| `other` | `other` |
| `point` | `point` |
| `level` | `level` |
| `metadata` | `metadata` |
| `metadata.input` | `full_address` |
