# アーキテクチャ

japanese_address_parser は、JavaScript のライブラリ [@geolonia/normalize-japanese-addresses](https://github.com/geolonia/normalize-japanese-addresses) の v3 系を Ruby に移植した gem である。Node.js は使わない。住所データは gem に含めず、実行時に配信 API から取得する。

このドキュメントには、いまのコードがどういう方針で、どう組まれているかを書く。上流の新しいバージョンを取り込む手順と、移植元との対応表は [upstream.md](upstream.md) にある。

## 設計方針

コードのコメントは、この表の番号を「方針3」のように参照する。番号は変えない。

| # | 方針 |
| --- | --- |
| 1 | 仕様は上流の JavaScript 実装である。追従しているバージョンは `lib/japanese_address_parser/upstream.rb` にある。v2 系は移植していない。 |
| 2 | level 8 (住居表示と地番) まで移植する。データの取得、値オブジェクト、キャッシュは level 8 を前提に作る。 |
| 3 | 公開する値オブジェクトは、配信データが持つ情報 (行政コード、カナ、ローマ字、郡、政令区、町字 ID、代表点) を持つ。値オブジェクトにしない情報 (住居表示と地番の生データなど) は `metadata` に残す。 |
| 4 | 出力は上流を再現する。`point` は `{lat, lng, level}` の形で、`level` は 0, 1, 2, 3, 8 のいずれかである。 |
| 5 | データは既定でリモート (`https://japanese-addresses-v2.geoloniamaps.com/api/ja`) から取得し、gem には含めない。`file://` とローカルのパスも取得先にでき、どちらでもファイルの一部だけを読める。 |
| 6 | スレッド安全性は、上流と同じく考慮しない。 |
| 7 | `call` は常に `Address` を返す。判別できなかった住所は level 0 の `Address` になる。データの取得に失敗したときだけ、`call` は `nil` を返し、`call!` は例外を発生させる。`level` の既定は 8 で、呼び出しごとに指定できる。 |
| 8 | テストは上流と同じく、配信中のデータを実際に取得して検証する。 |
| 9 | HTTP には標準ライブラリの `Net::HTTP` を使う。上流が依存する npm パッケージ `@geolonia/japanese-numeral` は、gem の中の1モジュールとして移植する。値オブジェクトは `Data.define` で作る。 |
| 10 | キャッシュは上流と同じ構成にする。町字の正規表現と、住居表示・地番のデータは LRU に入れる。ほかは取得したものを全件持つ。 |
| 11 | API は同期にする。上流の `async` 関数はふつうのメソッドに、`Promise.all` は順次の呼び出しに置き換える。 |

この表と矛盾する変更が要るときは、実装で避けて通らない。先にこのドキュメントを変えるプルリクエストを出し、変える理由をそこに書く。

## 全体の構成

呼び出しは次の表の上から下へ進む。`lib/japanese_address_parser/` の下のファイルを層ごとに並べた。

| 層 | ファイル | 役割 |
| --- | --- | --- |
| 公開 API | `lib/japanese_address_parser.rb`, `address.rb`, `prefecture.rb`, `city.rb`, `town.rb` | `call` と `call!`。正規化の結果を、利用者に返す値オブジェクトに組み替える |
| 正規化 | `normalize.rb`, `normalize_result.rb`, `normalize_result_point.rb` | 住所の文字列を都道府県、市区町村、町字、番地の順に判別する |
| 正規化の部品 | `cache_regexes.rb`, `dict.rb`, `kan2num.rb`, `zen2han.rb`, `patch_addr.rb`, `normalize_helpers.rb`, `utils.rb`, `dictionaries/`, `japanese_numeral.rb` | 照合に使う正規表現の生成とキャッシュ、表記ゆれの吸収 |
| データモデル | `data/` | 配信データ1件を表す値オブジェクト (`SinglePrefecture` など) |
| 取得 | `fetcher.rb`, `config.rb` | 配信データを HTTP またはファイルから読む |

公開 API の層と、表にない `exceptions.rb`、`upstream.rb`、`version.rb` が Ruby 独自である。それより下の層は上流のファイルと1対1に対応していて、各ファイルの先頭に移植元の URL がある。対応は [upstream.md](upstream.md) の表にある。

## 公開 API

使い方は README にある。ここには形を決めた理由を書く。

`JapaneseAddressParser.call(address, level: 8)` と `call!` が入口である。上流の `normalize` は、判別できなかった住所でも結果を返す。それに合わせて、`call` は判別できなかったことを失敗として扱わない (方針7)。

`call!` が `JapaneseAddressParser::NormalizeError` に変えるのは、データを取得できなかったことを表す例外だけである。`SocketError`、`SystemCallError`、`Net::OpenTimeout`、`Net::ReadTimeout`、`JSON::ParserError` がそれに当たる。取得先の URL のスキームが `http`、`https`、`file` のどれでもないときの `ArgumentError` は設定の誤りなので、そのまま呼び出し元に届く。

### 値オブジェクト

上流の結果は `pref`、`city`、`town` を文字列で持つ。Ruby では、それぞれを値オブジェクトにして `Address` の中に入れる (方針3)。どれも `Data.define` で作る。

| 値オブジェクト | フィールド |
| --- | --- |
| `Address` | `full_address`, `prefecture`, `city`, `town`, `addr`, `other`, `point`, `level`, `metadata` |
| `Prefecture` | `name`, `code`, `name_kana`, `name_romaji`, `point` |
| `City` | `name`, `code`, `county`, `ward`, `name_kana`, `name_romaji`, `point` |
| `Town` | `name`, `machiaza_id`, `chome`, `chome_n`, `koaza`, `point` |

`prefecture`、`city`、`town` は、そこまで判別できなかったとき `nil` になる。`point` は `NormalizeResultPoint` (`lat`, `lng`, `level`) で、`level` はその座標がどの粒度のものかを表す。`Town` は丁目を文字列 (`chome`、たとえば「一丁目」) と整数 (`chome_n`) の両方で持つ。配信データが両方を持っているためである。

`to_h` は Ruby 独自で、入れ子の値オブジェクトも Hash にする。`metadata` の中の値オブジェクトは Hash にしない。

### 設定

`JapaneseAddressParser.configure` で変えられる項目は `japanese_addresses_api`、`cache_size`、`geolonia_api_key` の3つである。`japanese_addresses_api` の値によって取得の方法が決まる。

| 値 | 取得の方法 |
| --- | --- |
| `http://` または `https://` で始まる | HTTP で取得する |
| `file://` で始まる | ファイルを読む |
| ほかのスキームで始まる | `ArgumentError` を発生させる |
| スキームがない | ローカルのパスとしてファイルを読む。上流にはない (方針5) |

取得したデータはプロセスの中にキャッシュされる。実行中に取得先を変えるときは `JapaneseAddressParser::CacheRegexes.reset!` でキャッシュを捨てる。

## データの取得

外部とのやりとりは `Fetcher.fetch` だけが行う。上流の `main-node.ts` にある `fetchOrReadFile` に当たる。`offset` と `length` の両方を渡すと、HTTP では `Range: bytes={offset}-{offset+length-1}` を付けて要求し、ファイルではその位置から `length` バイトを読む。

HTTP の `User-Agent` は上流の文字列を写さず、この gem の名前とバージョンを送る。配信元から見たクライアントはこの gem だからである。上流に合わせて戻さない。

### 配信データ

| 用途 | パス | 形式 | 取得 |
| --- | --- | --- | --- |
| 全都道府県と市区町村 | `/api/ja.json` | JSON | 全体 |
| 町字の一覧 | `/api/ja/{都道府県}/{市区町村}.json?v={updated}` | JSON | 全体 |
| 住居表示 | `/api/ja/{都道府県}/{市区町村}-住居表示.txt?v={updated}` | CSV | 一部 (`csv_ranges` の `住居表示`) |
| 地番 | `/api/ja/{都道府県}/{市区町村}-地番.txt?v={updated}` | CSV | 一部 (`csv_ranges` の `地番`) |

`updated` は `ja.json` の `meta.updated` である。データが更新されると URL が変わるので、古い応答を読まない。住居表示と地番のファイルは1つの市区町村の全町字を並べたもので、町字のデータにある `csv_ranges` が、その町字の分がどこからどこまでかを示す。読んだ部分は、先頭の1行を捨ててから、見出し行のある CSV として解析する。

### データを gem に含めない理由

2026年6月に、全 1,898 市区町村について配信データの大きさを測った。

| データ | 1ファイルの例 | 全国の合計 (推計) |
| --- | --- | --- |
| `ja.json` | 314 KB | 314 KB |
| 町字の JSON | 横浜市港北区 30 KB、京都市中京区 814 KB | 50 MB から 150 MB |
| 住居表示と地番の CSV | 世田谷区の住居表示 6.0 MB、地番 3.2 MB | 2 GB 以上 |

level 8 のデータは gem に入る大きさではない。町字までを入れる案は、gem が 100 MB 前後になるうえ、gem を更新するまでデータが古いままになる。そのため既定をリモートにし、手元に置きたい利用者は `file://` で自分のコピーを指す (方針5)。

### キャッシュ

キャッシュは `CacheRegexes` のモジュールのインスタンス変数に持つ。上流がモジュールのスコープの変数に持つのと同じである (方針10)。排他はしない (方針6)。

| キャッシュ | 持ち方 | キー |
| --- | --- | --- |
| 都道府県と市区町村の一覧 | 変数に1つ | なし |
| 都道府県の正規表現 | 変数に1つ | なし |
| 都道府県と同じ名前を含む市の正規表現 | 変数に1つ | なし |
| 市区町村の正規表現 | Hash (全件) | 都道府県コード |
| 町字の一覧 | Hash (全件) | 都道府県名と市区町村名 |
| 町字の正規表現 | `LruRedux::Cache` (上限は `cache_size`、既定 1000) | 都道府県コードと市区町村コード |
| 住居表示と地番 | 同じ `LruRedux::Cache` | 種別、都道府県コード、市区町村コード、町字名 |

町字の正規表現は1つの市区町村で数百になるので、件数に上限を付けている。

## 依存と Ruby のバージョン

実行時の依存は `csv` と `lru_redux` の2つである。`csv` は住居表示と地番の解析に使う。Ruby 3.4 から default gem でなくなったので gemspec に書いている。

Ruby は 3.3 以降を要求する。`Data.define` に必要なのは 3.2 だが、型検査に使う steep と typeprof の新しいバージョンが 3.3 を要求するため、3.2 では動かないようにした。CI は 3.3、3.4、4.0 でテストを実行する。

## 型

`sig/` に RBS があり、`bundle exec steep check` で `lib/` を検査する。`Steepfile` の診断は strict にしている。`lru_redux` には RBS がないので、使う範囲の型を `sig/lru_redux.rbs` に書いている。

## テスト

上流のテストを RSpec に移植している。移植したテストにはタグ `:upstream_port` を付け、ファイルの先頭に移植元を書く。

| 上流のテスト | 移植先 |
| --- | --- |
| `test/main/main.test.ts` | `spec/main_spec.rb` |
| `test/addresses/addresses.test.ts` と `addresses.csv` | `spec/addresses_spec.rb` と `spec/fixtures/addresses.csv` |
| `test/main/filesystem-api.test.ts` | `spec/filesystem_api_spec.rb` |
| `test/main/metadata.test.ts` | `spec/metadata_spec.rb` |

これらは配信 API に実際に要求を送る (方針8)。固定したデータで検証すると、配信データが変わって結果がずれても気付けないためである。上流と同じく、再試行もキャッシュもしない。そのためテストの実行にはネットワークが要り、配信データの更新で失敗することがある。座標はデータの更新で小数の末尾が動くので、`spec/support/match_close_to.rb` のマッチャで近い値かどうかを比べる。

`Fetcher` の HTTP の組み立て (URL、`Range` ヘッダ、API キー) だけは WebMock で検証し、実際の通信をしない。

上流にないテストは次のものである。

- 値オブジェクトの等値比較や `to_h` など、Ruby 独自の API
- JavaScript の正規表現エンジン (V8) と Ruby の Onigmo で結果が分かれた入力。見つけるたびに足す
- 取得先の分岐 (HTTP とファイル) と、ファイルの一部を読む処理
