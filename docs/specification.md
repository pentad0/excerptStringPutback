# excerptStringPutback 仕様

この文書は、書き出しと書き戻しの処理と、その間で受け渡す JSON を定義します。

このリポジトリのコマンド名は `excerptStringPutback` です。抽出した JSON の `program` には `excerptStringPutback` が入ります。`putback` は `program` を書き換えないので、`excerptTextPutback` が作った JSON も読めます。

先読み、後読み、後方参照は使えません。使えない構文は、抽出時にエラーになります。

## 1. テキストファイル

ツールが読むテキストファイルは次のいずれかです。

| `encoding` | BOM | 先頭バイト |
| --- | --- | --- |
| `UTF-8` | なし | なし |
| `UTF-8` | あり | `EF BB BF` |
| `UTF-16LE` | なし | なし |
| `UTF-16LE` | あり | `FF FE` |
| `UTF-16BE` | なし | なし |
| `UTF-16BE` | あり | `FE FF` |

BOM があるファイルは、その BOM で符号化を決めます。コマンドの `-encoding` と違っていても BOM を優先し、標準エラーにその旨を出します。`-encoding` とカタログの `encoding` は、大文字小文字とハイフンの有無を問わず受け取り、上の表記に揃えます。

BOM が無いファイルは、自動では判別しません。`-encoding` が必要です。英語の UTF-16 LE は `41 00 42 00` のようになり、NUL を含む UTF-8 としても合法です。テキスト内の制御コードにも NUL があり得るので、`00` の多さでは区別しません。

次のファイルはエラーです。

- UTF-8 として不正なバイト列
- UTF-16 のバイト数が奇数
- 対になっていないサロゲート
- UTF-32 の BOM（`FF FE 00 00` または `00 00 FE FF`）

読み込んだ文字列は、改行を変換せず、制御バイトも残したまま正規表現にかけます。バイト位置はファイル先頭から数えます。BOM の長さも位置に含まれます。UTF-8 の BOM は 3 バイト、UTF-16 の BOM は 2 バイトです。

復号した文字列から、ファイルの改行コードを1つ決めて `lineEnding` に書きます。数えるのは `\r\n`、単独の `\n`、単独の `\r` だけです。`\r\n` は1つとして数え、その中の `\r` と `\n` は別に数えません。

- 改行が1つも無いときは `LF`
- `\r\n` が最も多いときは `CRLF`
- 単独の `\n` が最も多いときは `LF`
- 単独の `\r` が最も多いときは `CR`

最も多いものが複数あるときは、ファイルの先頭に近い方にします。

## 2. 正規表現

パターンは JSON の `pattern` に1つだけ書きます。フラグ用のフィールドはありません。フラグはパターン先頭のインラインフラグです。

| フラグ | 意味 |
| --- | --- |
| `(?m)` | `^` と `$` を行ごとにする |
| `(?s)` | `.` を改行にも一致させる |
| `(?i)` | 大文字と小文字を区別しない |
| `(?U)` | 量指定子を非貪欲にする |

複数は `(?ms)` のようにまとめ、パターンの先頭に置きます。ツールは常にすべての一致を取るので、グローバル検索を意味するフラグはありません。

`.` が一致しないのは `\n` だけです。`\r` には一致します。`(?m)` の `$` は `\n` の直前に一致します。そのため `(?m)^(?Key<id>[^=]+)=(?Source<value>.*)$` を CRLF の行にかけると、原文の末尾に `\r` が残ります。行末の CR を原文に入れないときは、原文を `[^\r\n]*` のように書きます。

`(?m)^(.*)` を、末尾が改行のファイルにかけると、最終改行の直後に幅ゼロの一致ができます。このファイル末尾の幅ゼロ一致だけは項目にしません。行の途中にある空行（幅ゼロでも、ファイル末尾ではないもの）は項目にします。

### 2.1 原文とキー

1つの一致は1つの項目です。1つの正規表現から複数の原文を抜いても、項目は分けません。

括弧の役割は、`(?` の直後の単語で決まります。大文字と小文字は区別します。`<>` の中の名前は、ASCII の英数字と `_` です。

- `(?Key<名前>...)` はキーです。出てくる順に `keyNames` へ並べます。
- `(?Source<名前>...)` は原文です。出てくる順に `sourceNames` へ並べます。
- `(?:...)` はキャプチャしません。
- 名前の無い `(...)`、`(?P<名前>...)`、`(?<名前>...)`、`Key` でも `Source` でもない `(?単語<名前>...)` は抜き出しません。一致には参加します。エラーにはしません。
- `(?i)`、`(?m)`、`(?s)`、`(?U)`、`(?i:...)` はフラグです。

キーと原文の名前は1つの名前空間です。同じ名前が2回出てくるパターンはエラーです。先読み、後読み、後方参照はエラーです。

`(?Source<...>)` が1つも無いときは、一致全体が原文1つです。カタログの `sourceNames` は `[""]` です。項目の `source` はその一致全体を1つ入れた配列、`before` と `after` は `[""]` です。

`sourceNames` と項目の `source` は、配列の同じ位置が対応します。名前を項目へは書きません。その一致で `(?Source<...>)` が参加しなかった位置は、配列の位置をずらさないように残します。その位置の `source`、`before`、`after` は `""`、`sourceByteStart` は `-1`、`sourceByteLength` は `0` です。書き戻しではその位置を書きません。

`(?Source<名前>...)+` や `*` のように同じグループが繰り返すときは、そのグループの最後の繰り返しだけが残ります。

原文の範囲が重なるときはエラーです。入れ子の `(?Source<outer>(?Source<inner>...))` も重なりです。幅ゼロの原文が、別の原文の境界に隣り合うだけなら重なりではありません。

`before` の各要素は、一致全体のうち、同じ位置の原文より前です。`after` の各要素は、その原文より後ろです。参加した位置では `before[i]` + `source[i]` + `after[i]` が一致全体です。2つの原文のあいだは、前の原文の `after` と次の原文の `before` の両方に入ります。書き戻しが差し替えるのは各原文のバイト範囲だけなので、そのあいだの文字列はファイルに残ります。

例:

```text
pattern: (?m)^(?Key<key>[A-Z0-9_]+)=(?Source<value>.*)$
行:      MSG_01=Hello
```

| フィールド | 値 |
| --- | --- |
| `keyNames` | `["key"]` |
| `sourceNames` | `["value"]` |
| 項目の `key` | `["MSG_01"]` |
| `before` | `["MSG_01="]` |
| `source` | `["Hello"]` |
| `after` | `[""]` |

原文が2つの例:

```text
pattern: (?m)^(?Key<id>\d+)\t(?Source<title>[^\t]*)\t(?Source<body>.*)
行:      15\tHello\tWorld
```

| フィールド | 値 |
| --- | --- |
| `keyNames` | `["id"]` |
| `sourceNames` | `["title", "body"]` |
| 項目の `key` | `["15"]` |
| `before` | `["15\t", "15\tHello\t"]` |
| `source` | `["Hello", "World"]` |
| `after` | `["\tWorld", ""]` |

キーにする名前は、更新しても変わらない識別子だけにします。話者名や本文の一部に名前を付けると、そこが変わった行は `key` 方式では見つからず、後ろの方式へ回ります。

## 3. JSON

テキストファイル1つにつき JSON を1つ作ります。JSON 自体は常に UTF-8、BOM なし、インデント2スペースです。中身のある配列は要素を1行ずつにします。空の配列は `[]` のままです。`<` や `&` は `\u003c` の形にはしません。

未知のフィールドは、ツールが書き出すときに残しません。JSON に足しても、`putback` のあとには消えます。

フィールドは次の2段だけです。`program` は JSON の最初のフィールドです。項目の中には繰り返しません。書き戻しで更新する項目は、JSON 上でそれぞれのオブジェクトのなるべく後に置きます。先頭では `entries` のあとが `used`、`methods` です。項目では `status`、`matchedBy` が最後です。`putbackExcluded` を書くときは、`sourceByteLength` の次で、`status` の前です。

### 3.0 フォーマットバージョン

現在のツールは **1.4.0** です。`excerptStringPutback version` でも確認できます。書き出した JSON の `program` には、そのファイルを作成したプログラムの名前が入ります。このツールが作成したときは `excerptStringPutback` です。`toolVersion` には、そのファイルを抽出したツールのバージョンが入ります。`fileVersion` は、利用者がこの JSON ファイル自身の版を自由に書く目印です。`note` は、利用者が JSON の値を自由に書く欄です。どちらも中身は読みません。ツールは `program` も `toolVersion` も `fileVersion` も `note` も、最新かどうかや書き戻しの判定に使いません。`program` や `toolVersion` や `fileVersion` や `note` が無いファイルも読みます。

抽出が書く `formatVersion` は **5** です。各項目に `"putbackExcluded": false` を書きます。このキーは省きません。`putbackExcluded` というキーがあるカタログは形式 **5** です。`false` は書き戻します。`true` は書き戻し対象外です。形式 5 を書き戻すときも、各項目に `true` か `false` を書きます。無いキーと null は `false` として書きます。形式 4 と形式 5 を読みます。形式 4 には `putbackExcluded` が無く、全項目を書き戻します。書き戻しのあと形式 4 のままで、このキーは足しません。形式 4 の項目に `putbackExcluded` があると、値が `false` や null でもエラーです。キーが無い形式 5 も読みます。それ以外の `formatVersion` は読みません。フィールドが無い場合は 0 として扱い、エラーです。項目が 0 件の抽出も形式 5 です。以前のキー名 `excluded` は読みません。この改名では `formatVersion` を上げません。`excluded` は未知のフィールドなので、書き出すときに残しません。値が `true` でも書き戻し対象外にはしません。

| formatVersion | ツール | 内容 |
| --- | --- | --- |
| 1 | 1.0.0 | `(?P<名前>...)` をキー、最初の名前の無いキャプチャを原文にした初期形式。このツールは読まない |
| 2 | 1.1.0 | `(?Key<名前>...)` と `(?Source<名前>...)`。1マッチ1項目のまま `source` と `replacements` を配列にする。番号は `replacementNames` と `replacements` の 0 始まりのインデックス。0 未満は無効。このツールは読まない |
| 3 | 1.2.0 | `sourceByteStart` と `sourceByteLength`。方式名は `sourceByte`。`previousSource` は無い。書き戻しが更新するのは `used`、`methods`、`status`、`matchedBy`。実行順の先頭は `sourceByte`。このツールは読まない |
| 4 | 1.3.0 | `bom` の次に `lineEnding`。値は `LF`、`CRLF`、`CR`。`encoding` は `UTF-8`、`UTF-16LE`、`UTF-16BE`。抽出時にファイルの改行コードを1つ決める。書き戻しでは変えない。`putbackExcluded` は無い。このツールは読み、全項目を書き戻し、`formatVersion` は 4 のまま残す |
| 5 | 1.4.0 | 項目の `putbackExcluded`。抽出は各項目に `false` を書き、このキーは省かない。`false` は書き戻す。`true` は書き戻し対象外。このキーがあるカタログは形式 5。形式 5 の書き戻しも `true` と `false` を省かず書く |

JSON の形や、フィールドの意味、配列の並び、番号の数え方を変えるときは、必ず `formatVersion` を 1 増やしてからその形を書き出します。合わせてツールのバージョン番号も上げ、上の表に両方を残します。`formatVersion` を据え置いたまま、既存のファイルの意味が変わる変更をしてはなりません。形式 4 に `putbackExcluded` は足しません。無いときの意味は、これまでどおり全項目を書き戻すことです。

次の例は形式 5 です。各項目に `putbackExcluded` があります。

```json
{
  "program": "excerptStringPutback",
  "formatVersion": 5,
  "toolVersion": "1.4.0",
  "fileVersion": 1,
  "note": "",
  "file": "data/script.txt",
  "encoding": "UTF-8",
  "bom": false,
  "lineEnding": "LF",
  "pattern": "(?m)^(?Key<key>[A-Z0-9_]+)=(?Source<value>.*)$",
  "keyNames": [
    "key"
  ],
  "sourceNames": [
    "value"
  ],
  "replacementNames": [
    "ですます",
    "常体"
  ],
  "entries": [
    {
      "key": [
        "MSG_01"
      ],
      "before": [
        "MSG_01="
      ],
      "source": [
        "Hello"
      ],
      "after": [
        ""
      ],
      "replacements": [
        [
          "こんにちは"
        ],
        [
          "やあ\\n世界"
        ]
      ],
      "sourceByteStart": [
        7
      ],
      "sourceByteLength": [
        5
      ],
      "putbackExcluded": false,
      "status": "exact",
      "matchedBy": "sourceByte"
    },
    {
      "key": [
        "MSG_03"
      ],
      "before": [
        "MSG_03="
      ],
      "source": [
        "Yes"
      ],
      "after": [
        ""
      ],
      "replacements": [
        [
          "はい"
        ]
      ],
      "sourceByteStart": [
        39
      ],
      "sourceByteLength": [
        3
      ],
      "putbackExcluded": false,
      "status": "unmatched",
      "matchedBy": ""
    }
  ],
  "used": 1,
  "methods": [
    "sourceByte",
    "key",
    "exact",
    "context",
    "align",
    "revised"
  ]
}
```

### 3.1 先頭のフィールド

| フィールド | 意味 |
| --- | --- |
| `program` | この JSON を作成したプログラムの名前。JSON の最初のフィールド。抽出直後は `excerptStringPutback`。書き戻しでは変えない。空でも受け取る。判定には使わない |
| `formatVersion` | JSON の形式番号。読むのは 4 と 5。抽出が書くのは 5。`putbackExcluded` のキーがある書き出しも 5。それ以外はエラー |
| `toolVersion` | この JSON を抽出したツールのバージョン。書き戻しでは変えない。形式の判定には使わない |
| `fileVersion` | この JSON ファイルの版。利用者が自由に書く JSON の値で、どのファイルが新しいかの目印にする。抽出直後は `1`。このツールは中身を読まない。テキストへは書き込まない。入力に書いてあった値は、書き戻した JSON にこのツールの字下げで残す。欄が無いときは `1` を書く |
| `note` | 利用者が自由に書く欄。JSON の値なら何でもよい。抽出直後は `""`。このツールは中身を読まない。テキストへは書き込まない。入力に書いてあった値は、書き戻した JSON にこのツールの字下げで残す。欄が無いときは空文字を書く |
| `file` | 抽出したテキストファイルのパス。区切りは `/`。書き戻しでは変えない |
| `encoding` | `UTF-8`、`UTF-16LE`、`UTF-16BE` のいずれか。抽出時に決める。書き戻しでは種類を変えず、表記をこの3つへ揃える。BOM が無いファイルを読むときの指定になる。大文字小文字とハイフンの有無は受け取る |
| `bom` | 抽出したファイルに BOM があったか。書き戻しでは変えない |
| `lineEnding` | ファイルの改行コード。`LF`、`CRLF`、`CR` のいずれか。抽出時に第1節の規則で決める。`bom` の次に書く。書き戻しでは変えない。欄が無いときは `LF`。それ以外はエラー |
| `pattern` | 抽出と書き戻しの両方で使う正規表現 |
| `keyNames` | `(?Key<名前>...)` の名前。左から並ぶ。無ければ `[]` |
| `sourceNames` | `(?Source<名前>...)` の名前。左から並ぶ。原文グループが無いときは `[""]`。項目の `source` と同じ位置が対応する。書き戻しでは変えない。今のパターンと違うときは警告を出す |
| `replacementNames` | 変更後文字列の番号の表示名。0番が先頭。抽出直後は `["changed"]`。書き戻しの判定には使わない |
| `entries` | 切り出した文字列。ファイル順 |
| `used` | `-number` も `-source` も省略したときに書き戻す対象。0 以上の整数ならその番号の変更後文字列。`"source"` なら各項目の `source`。抽出直後は `0`。番号で書き戻したあとはその番号。`-source` で書き戻したあとは `"source"`。欄が無いときは 0。0 未満と、`"source"` 以外の文字列はエラー。`entries` のあと |
| `methods` | 有効な方式。省略時は6つ全部。`[]` は全部無効。JSON の最後のフィールド |

`methods` に書く順序は保存時に実行順へ並べ直します。実行順は常に `sourceByte`、`key`、`exact`、`context`、`align`、`revised` です。

### 3.2 項目のフィールド

| フィールド | 意味 |
| --- | --- |
| `key` | `keyNames` と同じ順の、その一致の識別子。個数は `keyNames` と一致する |
| `before` | 一致全体のうち、同じ位置の原文の前。`source` と同じ長さ |
| `source` | 原文の配列。NFC にはしない。`sourceNames` と同じ長さ |
| `after` | 一致全体のうち、同じ位置の原文の後。`source` と同じ長さ |
| `replacements` | 変更後文字列。外側が番号、内側が `source` と同じ位置。0番が先頭。抽出直後は、その項目の `source` を1行だけ入れた配列 |
| `sourceByteStart` | 各原文のファイル先頭からのバイト位置。参加しなかった位置は `-1`。抽出時の位置のまま書き戻しでは変えない |
| `sourceByteLength` | そのバイト長。参加しなかった位置は `0`。書き戻しでは変えない |
| `putbackExcluded` | 形式 5 の項目が持つ真偽値。`false` は書き戻す。`true` は書き戻し対象外。無いときと null は `false`。文字列や数値など真偽値でない値は JSON の形式エラー。形式 4 にこのキーがあると、値にかかわらずエラー。抽出は各項目に `false` を書き、省かない。形式 5 の書き戻しも `true` と `false` を省かない。`sourceByteLength` の次、`status` の前。以前のキー `excluded` は読まない |
| `status` | `exact`、`revised`、`unmatched`、または抽出直後の `""`。`exact` は、書き戻した枠の文字列がカタログの `source` と同じ。`revised` は、その枠の文字列が `source` と違う。書き込む変更後文字列では分けない。項目の後ろから2番目 |
| `matchedBy` | その回の書き戻しで使った方式名。書いていなければ `""`。項目の最後のフィールド |

`replacements` の `"やあ\\n世界"` は、テキスト内ではバックスラッシュと `n` の2文字です。本物の改行を含む `source` は、JSON 上では `\n` または `\r` です。NUL などは `\u0000` のようにエスケープします。引用符の内側に、エスケープしていない改行は置けません。

`source` は原文のまま比較します。書き込む変更後文字列だけを NFC にします。`-source` で書き込む原文は NFC にしません。周囲のバイトは、符号化し直しても同じになる範囲ではそのまま残します。

### 3.3 変更後文字列の番号

番号は 0 から数えます。`replacementNames` と、各項目の `replacements` の外側の配列のインデックスです。0 が先頭です。書き戻し1回につき、ファイル全体で1つの番号だけを使います。項目ごとに選ぶフィールドはありません。0 未満は無効です。

- その番号の行が `replacements` に無い項目は、テキストファイルへ書きません。
- ある行の内側が `source` より短いときは、書いてある位置だけを書き、足りない位置は書きません。
- 内側の文字列が空の位置は、その原文の範囲を空文字で置き換えます。
- `sourceByteStart` が `-1` の位置は書きません。
- 書かなかった項目の `replacements` は残します。
- 実行した番号は、終わったときに `used` へ上書きします。
- `-number` も `-source` も省略したときは `used` を使います。整数ならその番号、`"source"` なら各項目の `source` を書きます。欄が無いときは 0 です。
- `-source` を付けたときは、番号を使わず各項目の `source` を書きます。終わったときに `used` を `"source"` にします。`-number` と同時に指定したときはエラーです。`-source` は値を取りません。

途中の変更後文字列を消すときは、全項目の同じ番号と、`replacementNames` の同じ位置をまとめて消します。番号は外側の配列の位置そのものなので、途中を消すと後ろの番号が繰り上がります。

## 4. 書き出し

`excerpt` はテキストファイルと正規表現から、新しい JSON を作ります。既存の JSON に入っている変更後文字列も、項目の `putbackExcluded` も引き継ぎません。書き出す各項目の `putbackExcluded` は `false` です。このキーは省きません。`formatVersion` は 5 です。変更後文字列を残したまま更新するのは `putback` だけです。

手順は次のとおりです。

1. ファイルを第1節の規則で読む。
2. `pattern` をコンパイルし、名前と原文のキャプチャを決める。
3. ファイルの前から順に、重ならない一致を取る。
4. 各一致から `key`、`before`、`source`、`after`、`sourceByteStart`、`sourceByteLength` を作る。
5. `formatVersion` は 5、`program` は `excerptStringPutback`、`toolVersion` は実行中のツールのバージョン、`fileVersion` は `1`、`note` は空文字、`lineEnding` は第1節の規則で決める。各項目の `replacements` は `source` を1行だけ入れた配列、`replacementNames` は `["changed"]`、`status` と `matchedBy` は空文字、`putbackExcluded` は `false`、`used` は 0 にする。`sourceNames` はパターンの原文名、原文グループが無いときは `[""]` にする。
6. `methods` は、コマンドで無効にしていない方式を実行順で入れる。

`changed` は、0番の変更後文字列の表示名です。中身は原文の複製で、人が書き換えてから書き戻します。`replacementNames` は対応づけには使いません。原文が空の位置は、変更後文字列も空になります。空の変更後文字列も書き戻し、その位置を空にします。

原文の範囲が重なる一致はエラーです。通常の検索は重ならない一致だけを返すので、通常のパターンでは起きません。

## 5. 書き戻し

`putback` は、カタログの `pattern` を今のテキストファイルに掛け直し、既存の項目と対応づけます。テキストファイルを `-o` へ書き、カタログの対応づけ結果を更新します。`-o` と入力のテキストファイルが同じパスのときは、そのファイルを更新します。別のパスのときは、元のテキストファイルは変更しません。書く文字列は、`-source` のときは各項目の `source`、それ以外は選んだ番号の変更後文字列です。

読む符号化はカタログの `encoding` を指定として使い、ファイル側に BOM があれば、その回の読み込みと出力だけ BOM を優先します。カタログの `encoding` は種類を変えず、表記を `UTF-8`、`UTF-16LE`、`UTF-16BE` に揃えます。`bom`、`lineEnding`、`file` は変えません。

有効な方式はカタログの `methods` です。`-disable` で外した方式は、その1回だけ使いません。保存する `methods` からは消しません。

対応づけは、有効なものだけを次の順で行います。前の方式が使った項目と、今のファイル側の枠は、後ろの方式では使いません。各方式は、自分の規則で一意に決まるときだけ結びます。

`putbackExcluded` が `true` の項目は、どの方式の候補にもしません。ファイル側の枠も取らないので、ほかの項目がその枠を取れます。`key`、`exact`、`context` で数える本数にも入れません。対象外が抜けて残りが1件だけなら、その方式は残った項目を結びます。`align` と `revised` の区間の行にも入れません。テキストへは1バイトも書きません。`-source` でも、選んだ番号の行があっても同じです。`putbackExcluded`、`replacements`、`source`、`key`、`before`、`after`、`sourceByteStart`、`sourceByteLength`、`status`、`matchedBy` は変えません。

### 5.1 `sourceByte`

項目に記録した各位置の `sourceByteStart`、`sourceByteLength`、`source` が、今のファイルの1つの一致の同じ位置とすべて一致し、その範囲が今のファイル上でも同じ文字列に復号できるとき結びます。`sourceByteStart` が `-1` の位置は、両側とも参加していないときに一致します。その条件を満たす未使用の一致が1つだけのときに結びます。

ファイルの前にバイトが増えると、この方式は外れます。あとの方式が続きを見ます。バイト範囲と原文が一致する項目は、`key` より先に結びます。前後の文字が変わっていても、その範囲が同じならこの方式が取ります。前後で区別したいときは `-disable sourceByte` を使います。

### 5.2 `key`

`keyNames` が空なら何もしません。カタログの `keyNames` に、今のパターンへ存在しない名前があるときも何もせず、警告を出します。

今の一致から名前で値を集め、カタログの `keyNames` の順に並べます。その配列が項目の `key` と完全に一致し、古い側と新しい側の両方でその配列が1回だけなら結びます。同じ配列が2件以上あるものは、この方式では書きません。

文面が変わっていても、識別子が一致すれば結びます。`sourceByte` が結んだ項目と枠は使いません。

### 5.3 `exact`

まだ残っている項目と一致のうち、`source` の配列が古い側と新しい側の両方で1回だけ現れるものを結びます。位置が前後にずれていても結びます。同じ配列が2回以上あるものは、この方式では書きません。

### 5.4 `context`

`before` と `after` の要素に1つでも空でない文字列があるものだけを見ます。`before`、`source`、`after` の配列が古い側と新しい側の両方で1回だけ一致すれば結びます。`before` と `after` の要素がすべて空の項目は、この方式では何もしません。

### 5.5 `align` と `revised`

ここまでで結びつかなかった行を、ファイル順の差分で見ます。すでに結んだ対のうち、古い順と新しい順が交差しないものを杭にします。杭と杭のあいだだけを、それぞれ別に比較します。杭の反対側にある行同士は結びません。

例として、古い並びが `keep-a`、`move-me`、`keep-b`、新しい並びが `NEW`、`keep-a`、`keep-b` のとき、`keep-a` と `keep-b` が杭です。`NEW` は先頭の追加、`move-me` は削除なので、互いには書きません。

`align` が有効なら、区間の中で原文が同じ行を最長共通部分として結びます。`matchedBy` は `align`、`status` は `exact` です。

`revised` が有効なら、その共通部分をさらに杭にして、削除と追加の本数が同じ区間を上から順に結びます。本数が違う区間は書きません。`matchedBy` は `revised` です。`source` の配列が今の一致と同じなら `status` は `exact` です。いずれかの位置が違えば `status` は `revised` です。`source` は更新しません。

`align` を無効にして `revised` だけを有効にすると、杭と杭のあいだ全体が1つの区間になります。その区間の本数が同じなら、上から順に結びます。前の方式を無効にすると区間が広がり、ファイルの広い範囲を順番で結ぶことがあります。文面の変わった枠へ変更後文字列を載せないときは `revised` を無効にします。

更新で増えた一致は、テキストファイル側の原文のまま残します。JSON には自動では追加しません。消えた一致の項目は JSON に残し、`putbackExcluded` が `true` でない項目は `status` を `unmatched`、`matchedBy` を空にします。`source` は更新しません。`replacements` は残します。

カタログの `sourceNames` の並びが、今のパターンの原文名と違うときは警告を出します。`key` 方式は、この警告では無効にしません。`sourceNames` は上書きしません。

### 5.6 実際に書くとき

番号で書き戻すとき、対応が決まった項目でも、選んだ番号の行が `replacements` に無いときは、テキストファイルは変えません。その項目は `status` が `unmatched`、`matchedBy` が空です。`putbackExcluded` が `true` の項目は、対応が付いても付かなくてもテキストを変えません。`status` と `matchedBy` もそのままです。

選んだ番号の行がある項目は、その行に書いてある位置だけを差し替えます。空文字も含めます。`sourceByteStart` が `-1` の位置は残します。差し替えるのは、その回に読み直した原文のバイト範囲です。一致の外側と、原文と原文のあいだは残します。差し替えは開始位置、長さ、配列の位置の順に組み立て、結果を読んだときと同じ符号化と BOM で出力します。変更後文字列は NFC にしてから符号化します。

`-source` のときは、番号の行の代わりに各項目の `source` を差し込みます。空文字も含めます。`sourceByteStart` が `-1` の位置は残します。`source` が一致の位置より短いときは、書いてある位置だけを書きます。長い分は書きません。NFC にはせず、原文のまま符号化します。`replacements` は残します。`used` は `"source"` にします。

書き戻しで更新するのは、先頭の `used` と `methods`、`putbackExcluded` が `true` でない項目の `status` と `matchedBy` だけです。`-source` のときは `used` を `"source"` にします。`methods` は実行順へ並べ替えます。`-disable` で外した方式は消しません。`toolVersion`、`bom`、`lineEnding`、`file`、`sourceNames`、`key`、`before`、`source`、`after`、`sourceByteStart`、`sourceByteLength` は変えません。`encoding` は種類を変えず、表記だけ揃えます。`program`、`fileVersion`、`note`、`pattern`、`keyNames`、`replacementNames`、`replacements` も変えません。形式 5 では、各項目の `putbackExcluded` を `true` または `false` のまま書きます。省きません。無いキーと null は `false` として書きます。形式 4 にはこのキーを足しません。

書き込んだ項目は次のようにします。

- `source` の配列が今の一致と同じなら `status` は `exact`
- いずれかの位置が違えば `status` は `revised`
- `matchedBy` は、その項目を結んだ方式名

`exact` と `revised` の違いは、カタログに保存してある `source` と、今のファイルで対応づいた枠の文字列が同じかどうかです。書き込む変更後文字列の中身は、この判定に入りません。

たとえば、抽出したときファイルには `Hello` とあり、その項目の `source` も `Hello`、書き込む変更後文字列は `こんにちは` だとします。ファイルがまだ `Hello` のままなら、`こんにちは` を上から書いても `status` は `exact` です。そのあとファイル側が `Hi` に変わってから書き戻すと、上に `こんにちは` を書いても `Hello` を書いても `status` は `revised` です。

`sourceByteStart` は抽出したときの位置のままです。ファイルの前にバイトが増えたり、その位置の原文が変わったりすると、次の `sourceByte` は外れます。外れたときは後ろの方式が探します。

`matchedBy` と `status` は、書き戻しのたびに、`putbackExcluded` が `true` でない項目を書き直します。JSON の変更後文字列を手で直しても、次に書き戻すまでは `matchedBy` は変わりません。`program` と `toolVersion` は、入力の JSON に書いてあった文字列のまま残します。`fileVersion` と `note` は書き戻しで読みません。入力に書いてあった JSON の値を残します。`fileVersion` が無ければ `1`、`note` が無ければ空文字を書きます。

標準エラーに出す書き戻した件数と、対応しなかった件数は、`putbackExcluded` が `true` の項目を除いた数です。対象外の項目は、対応しなかった件数に入れません。

書き戻す項目が0件でも、符号化し直したテキストファイルを出力します。変更が無ければ、入力と同じバイト列になります。

## 6. コマンド

```text
excerptStringPutback excerpt [-language en|ja] -encoding <符号化> -pattern <正規表現> [-disable <方式>] -o <出力.json> <テキストファイル>
excerptStringPutback excerpt [-language en|ja] -encoding <符号化> -pattern-file <ファイル> [-disable <方式>] -o <出力.json> <テキストファイル>
excerptStringPutback putback [-language en|ja] -number <番号> -o <出力ファイル> [-json-out <JSON>] [-disable <方式>] <カタログ.json> <テキストファイル>
excerptStringPutback putback [-language en|ja] -source -o <出力ファイル> [-json-out <JSON>] [-disable <方式>] <カタログ.json> <テキストファイル>
```

| 終了コード | 意味 |
| --- | --- |
| 0 | 完了。対応しなかった項目があっても 0 |
| 1 | ファイル、符号化、正規表現、JSON のエラー |
| 2 | 引数の不足や未知のコマンド |

標準出力には結果のファイルを書きません。経過と警告は標準エラーです。エラー、警告、使い方などのメッセージは、`-language` で英語（`en`）と日本語（`ja`）に切り替えます。省略したときは OS の表示言語に合わせます。表示言語が日本語ならメッセージは日本語、英語なら英語、それ以外は英語です。`-pattern-file` は先頭の UTF-8 BOM を外し、末尾の改行を1つだけ除いてパターンにします。

`-disable` はカンマ区切りです。未知の方式名はエラーです。`-source` は値を取りません。`-number` と同時に指定するとエラーです。

## 7. 人が変えてよいフィールド

人が変えてよいのは、原則として `replacementNames`、`fileVersion`、`note`、各項目の `replacements` と `putbackExcluded` です。`fileVersion` は、その JSON がどの版かを人が見分けるための値です。`fileVersion` と `note` には JSON の値を自由に書けます。このツールは中身を読まず、テキストへも書き込みません。`putbackExcluded` が `true` の項目は書き戻し対象外です。書き戻しではこの値を変えません。`source`、`key`、`before`、`after`、`sourceByteStart`、`sourceByteLength`、`pattern`、符号化は、書き戻しの対応づけに使います。書き戻しでは変えません。`source` を人が書き換えると、対応づけに使う文字列と、`-source` が書き込む文字列の両方が変わります。

JSON は UTF-8（BOM なし）で保存します。

このツールは、その JSON を `putback` で受け取ります。
