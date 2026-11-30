# excerptStringPutback

正規表現でテキストから文字列を抜き出し、編集した変更後文字列を同じ位置へ書き戻すツールです。受け渡しは JSON です。正規表現、符号化、JSON の意味は [docs/specification.md](docs/specification.md) を正とします。

## 使い方

```text
excerptStringPutback excerpt -encoding UTF-8 -pattern "<正規表現>" -o script.json script.txt
excerptStringPutback putback -number 0 -o script.txt script.json script.txt
excerptStringPutback version
```

`excerpt` は JSON を作り、テキストは変えません。編集するのは各項目の `replacements` です。`putback` は `-number` で選んだ変更後文字列をテキストへ書き戻します。番号を省くと JSON の `used` を使います。原文を書き戻すときは `-source` を付けます。

パターンは `-pattern` か `-pattern-file` のどちらかです。書き戻し後の JSON を別のファイルにするときは `-json-out` を付けます。`-o` を入力のテキストと同じパスにすると、そのファイルを更新します。

終了コードは 0 が完了、1 が処理のエラー、2 が引数のエラーです。メッセージは `-language en` または `-language ja` で切り替えます。省略時は OS の表示言語に合わせ、日本語と英語以外は英語です。

## 必要環境

ビルドとテストには .NET 8 以降の SDK が必要です。

| スクリプト | 出力 |
| --- | --- |
| `bat/win-x64.bat` | `bin/win-x64/excerptStringPutback.exe` |
| `bat/linux-x64.sh` | `bin/linux-x64/excerptStringPutback` |
| `bat/dll.bat` | `bin/dll/excerptStringPutback.dll` |

exe と Linux の実行ファイルは .NET 無しで動きます。DLL を読む側には .NET 8 以降が必要です。実行ファイルと DLL はリポジトリに含まれません。

## テスト

```bash
dotnet test ExcerptStringPutback.sln
```

## 構成

```text
src/ExcerptStringPutback/            コンソールアプリ
tests/ExcerptStringPutback.Tests/    テスト
bat/                                 実行ファイルと DLL を作る
docs/specification.md                仕様
```
