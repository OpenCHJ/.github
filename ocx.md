# OpenCHJ XML 文書定義

OpenCHJのための二つのXML文書定義を策定しています（ドラフト版）。

### [OCX-mini](ocx-mini.md)

- [https://openchj.github.io/ocx-mini](https://openchj.github.io/ocx-mini)

### [OCX-standard](ocx-standard.md)

- [https://openchj.github.io/ocx-standard](https://openchj.github.io/ocx-standard)
- [OCX Standard の作り方（OCX のタグだけで書く場合）](ocx-standard-guide.md)
- [OCX Standard の作り方（XHTML のタグを少し使う場合）](ocx-standard-xhtml-guide.md)
- 検証用スキーマ（XSD・Schematron）: [付録 B.1](ocx-standard.md#b1-スキーマ)
- [返り点付き漢文の OCX 変換ツール](kunten2ocx.md)（返り点を付けた漢文を `ocx:del` / `ocx:ins` に変換）

### [形態論情報データの形式](ocx-morph.md)

- OCX 文書を形態素解析した結果（形態論情報データ）のファイル形式です。

### [解析指定ファイル（def ファイル）の書き方](ocx-def.md)

- 国立国語研究所の形態論情報データベースに入れるための短単位解析ツールで利用する設定ファイルの書き方です。XML 文書を解析するときに XML と一緒に用意し、どのタグが文の切れ目か、どの辞書を使うか、などを指定します。
- OCX Standard 用の def ファイル: [xml2db_ocx-standard.def](sample/xml2db_ocx-standard.def)
