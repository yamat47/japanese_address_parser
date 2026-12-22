# japanese_address_parser

A Ruby gem that normalizes Japanese addresses. Its core is a file-by-file port of the JavaScript
library `@geolonia/normalize-japanese-addresses` (v3), and it fetches the address data at run
time. Nothing here runs on Node.js.

## Where things are written

- `README.md`: how the gem is used.
- `CONTRIBUTING.md`: setup, the checks to run, how a pull request is titled.
- `docs/architecture.md`: the design policies, the layers under `lib/`, how data is fetched and
  cached, how the tests are organized.
- `docs/upstream.md`: the rules of porting, the steps for taking a new upstream version, and the
  table of upstream files against Ruby files.
- `docs/releasing.md`: labels, version numbers, and the release steps.

The skills under `.claude/skills/` are installed from yamat47/github-toolkit and updated by
`.github/workflows/update-skills.yml`. Do not edit them here.

Comments in the code cite these documents by number ("方針3" is a policy in
`docs/architecture.md`, "移植ルール4" a rule in `docs/upstream.md`). Keep the numbers when you
edit either list.

## Rules

- A file that starts with `# Port of:` is a translation of the upstream file named there. Do not
  refactor it, rename things in it, or fix what looks wrong: it has to keep returning what the
  upstream returns. Read the rules in `docs/upstream.md` before changing one.
- What is written for Ruby and has no upstream is the public API layer
  (`lib/japanese_address_parser.rb`, `address.rb`, `prefecture.rb`, `city.rb`, `town.rb`) and
  `exceptions.rb`, `upstream.rb`, `version.rb`.
- The policies in `docs/architecture.md` are decided. When a task cannot be done without going
  against one, stop and ask the owner. A change of policy starts as a pull request to that
  document.
- Look up what the documents, the code, or the upstream repository can answer. Ask the owner
  what they cannot: how a behaviour should be read, a trade-off nobody has made yet.
- `bundle exec rspec` sends requests to `japanese-addresses-v2.geoloniamaps.com`, so it needs
  network access, and it can fail because the published data changed. When a spec you did not
  touch fails, run it on `main` before looking for the cause in your change.
- Before calling a change done, run `bundle exec rspec`, `bundle exec rubocop` and
  `bundle exec steep check`.
- Commit and push only when the owner asks.

## Language

The README, the documents under `docs/` and the comments in the code are in Japanese. Commit
messages and pull request titles are in English, with no Conventional Commits type. A pull
request body keeps the Japanese template and adds its own text in English.
