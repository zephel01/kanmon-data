# kanmon-data

[kanmon](https://github.com/zephel01/kanmon) が使うデータを配るリポジトリです。コードは置きません。

## AS のデータ（Release「asn-data」）

kanmon（v0.5.1〜）が、宛先の AS・回線の種類（クラウド / CDN / 住宅用）・登録国を手元で引くためのデータです。

| ファイル | 中身 |
|---|---|
| `asn.kasn.gz` | KASN1 形式（gzip、約 3MB）。範囲・AS 番号・国は全部、AS の名前は kanmon の一覧にある AS だけ |
| `asn.kasn.gz.sha256` | 上の SHA-256。kanmond はこれを照合する |

- 更新：`.github/workflows/asn-data.yml` が週 1 回（月曜 3:17、日本時間）、iptoasn.com から取り、kanmon の `tools/asn-data/build_asn.py` で縮める。中身が変わったときだけ差し替える
- 利用者の kanmond は iptoasn.com には行かず、ここから 7 日ごとに `.sha256` を見て、変わっていれば取る
- 形式と作り方は kanmon の [tools/asn-data/README.md](https://github.com/zephel01/kanmon/blob/main/tools/asn-data/README.md) を見てください

## 既知の悪性パッケージの一覧（Release「mal-data」）

kanmon（v0.5.9〜）が、パッケージを手元で照合するための一覧です。`mal.kmal.gz` は npm・PyPI だけ、`mal2.kmal.gz` は RubyGems・Go・crates.io・Packagist も含みます（kanmon v0.5.14〜の既定）。

| ファイル | 中身 |
|---|---|
| `mal.kmal.gz` | KMAL1 形式（gzip、約 2.3MB）。エコシステム・名前・OSV の id・悪性の版 |
| `mal.kmal.gz.minisig` | minisign 2（SLH-DSA）の署名。kanmond・kanmonctl は署名が合わない一覧を使わない |
| `mal.kmal.gz.sha256` | 上の SHA-256 |
| `mal2.kmal.gz`・`.minisig`・`.sha256` | 6 エコシステムの一覧と、その署名・SHA-256（kanmon v0.5.14〜。v0.5.13 以前は知らないエコシステムの行があると一覧全体を拒むので、`mal.kmal.gz` も残している） |

- 更新：`.github/workflows/mal-data.yml` が毎日（4:43、日本時間）、OpenSSF Malicious Packages を取り、kanmon の `tools/mal-data/build_mal.py` で縮めて署名する。中身が変わったものだけ差し替える。件数が急に減ったとき（全体・エコシステムごとの下限、npm・PyPI の数が 2 つの一覧で違う等）は配らない
- 署名の秘密鍵は Secrets の `MINISIGN_SECRET_KEY`、公開鍵は Variables の `MINISIGN_PUBLIC_KEY`（kanmon に埋め込んだものと同じ）
- 形式と鍵の扱いは kanmon の [docs/mal-data.md](https://github.com/zephel01/kanmon/blob/main/docs/mal-data.md) を見てください

## ライセンス

- AS のデータ：元データは [iptoasn.com](https://iptoasn.com/) のもので、Public Domain（PDDL v1.0）です。
- 悪性パッケージの一覧：元データは [OpenSSF Malicious Packages](https://github.com/ossf/malicious-packages)（Apache-2.0）です。
