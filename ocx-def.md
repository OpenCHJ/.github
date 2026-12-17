# 解析指定ファイル（def ファイル）の書き方

最終更新日: 2026-12-17 小木曽

このページでは、XML 文書を形態素解析（短単位解析）するときに、XML と一緒に用意する **解析指定ファイル（def ファイル）** の書き方を説明します。

def ファイルは、国立国語研究所（国語研）の形態論情報データベースに入れるデータを作るための短単位解析ツールで利用する設定ファイルで、「このXMLをどう読んで、どう解析するか」を書きます。
XMLと一緒に渡してください。プログラムを読む必要はありません。メモ帳などで編集できます。

XML 文書そのものの書き方は [OCX Standard](ocx-standard.md) を、解析結果のファイルの形式は [形態論情報データの形式](ocx-morph.md) を参照してください。
OCX Standard の文書であれば、[例4](#例4-ocx-standard-のxml) の def ファイルをそのまま使えます。

## 目次
- [1. 書き方のきまり](#1-書き方のきまり)
- [2. 設定の一覧](#2-設定の一覧)
- [3. 使える辞書の名前](#3-使える辞書の名前)
- [4. 設定ごとの説明](#4-設定ごとの説明)
- [5. そのまま使える例](#5-そのまま使える例)
- [6. よくある間違いとエラー](#6-よくある間違いとエラー)

---

## 1. 書き方のきまり

| きまり | 内容 |
|---|---|
| 1行に1つの設定 | `設定名` ＋ 区切り ＋ `値` の形で書きます。 |
| 区切りは**タブ**か**半角スペース** | どちらでも読めます（スペースをいくつ並べてもかまいません）。ただし、**値の中に空白を入れたいとき**（`proc[name="a b"]` など）は、タブで区切ってください。 |
| 値が複数あるとき | 値と値の間も、同じ区切りで並べます。 |
| `#` で始まる行 | コメントです。メモに使えます。プログラムは読み飛ばします。 |
| 空行 | あってもかまいません。 |
| 文字コード | UTF-8 で保存してください。 |
| タグ名の `/` | 先頭に `/` を付けると**閉じタグ**（`</s>` など）、付けないと**開きタグ**（`<s>` や `<lb/>`）を表します。 |

---

## 2. 設定の一覧

書き方の例の `⇥` は、区切り（タブ）を表します。

### 必ず書くもの

| 設定名 | 意味 | 書き方の例 |
|---|---|---|
| `ROOT_TAG_NAME` | XML全体を囲む一番外側のタグ名 | `ROOT_TAG_NAME` ⇥ `sample` |
| `FILE_NAME_SRC` | ファイルの名前（ID）をどのタグのどの属性から取るか。タグ名と属性名をタブで区切る | `FILE_NAME_SRC` ⇥ `sample` ⇥ `sampleID` |
| `EOS_TAG_NAMES` | 文の切れ目になるタグ。ここで文を区切って解析する | `EOS_TAG_NAMES` ⇥ `/s` |

### 必要なときだけ書くもの

| 設定名 | 意味 | 書き方の例 |
|---|---|---|
| `CORPUS_NAME` | コーパスの名前そのもの。書くと、出力フォルダに `corpusName.txt` ができる（`CORPUS_NAME_SRC` とは同時に書けない） | `CORPUS_NAME` ⇥ `サンプルコーパス` |
| `CORPUS_NAME_SRC` | コーパスの名前をどのタグのどの属性から取るか（`FILE_NAME_SRC` と同じ書き方）。書くと、出力フォルダに `corpusName.txt` ができる | `CORPUS_NAME_SRC` ⇥ `ocx:doc` ⇥ `corpusName` |
| `RUBY_TAG_NAMES` | ルビを表すタグと、読みが入っている属性。タグ名と属性名をタブで区切る（複数組を並べてもよい） | `RUBY_TAG_NAMES` ⇥ `r` ⇥ `rt` |
| `NAMESPACE` | 接頭辞と名前空間URI。書くと、XMLでの接頭辞の書き方に関係なく、名前空間でタグを見分ける（OCX Standard 向け） | `NAMESPACE` ⇥ `ocx` ⇥ `https://openchj.github.io/ns/ocx` |
| `CHAR_UNIT` | 文字の単位（位置の数え方）。`grapheme`（書記素クラスタ。書かないときはこれ）か `codepoint`（コードポイント。OCX Standard） | `CHAR_UNIT` ⇥ `codepoint` |
| `SUW_BOUNDARY_TAG_NAMES` | **語の切れ目に必ずなるタグ**。このタグをまたいで語を作らない（改行を表す `lb` など） | `SUW_BOUNDARY_TAG_NAMES` ⇥ `lb` |
| `DIC2_TAG_NAMES`（`DIC1_…` `DIC3_…` も同様） | このタグの内側だけ、**2番目（3番目）の辞書**で解析する（会話文だけ別の辞書にする、など）。タグ名のほか、属性の条件も書ける（下の「タグ名の指定」） | `DIC2_TAG_NAMES` ⇥ `speech` |
| `KATA2HIRA_TAG_NAMES` | このタグの内側の全角カタカナを、ひらがなに直して解析する。書き方は `DIC2_TAG_NAMES` と同じ | `KATA2HIRA_TAG_NAMES` ⇥ `proc[norm=kata2hira]` |

### 解析のしかたの設定（省略できます）

| 設定名 | 意味 | 書き方の例 |
|---|---|---|
| `MECAB_DICS` | 使う辞書の名前。1つだけでもよい。複数ならタブで並べる（最初が基本の辞書、2番目以降が `DIC2_…` などで切り替わる辞書） | `MECAB_DICS` ⇥ `kinsei-bungo` |
| `NUMTRANS` | 数の表記（漢数字・算用数字など）を、解析の前に整えるか。`yes` か `no` | `NUMTRANS` ⇥ `yes` |
| `NUM_TABLE` | 数の位置の一覧（`num-tbl.txt`）を作るか。`yes` か `no`。書かないと `NUMTRANS` と同じになる | `NUM_TABLE` ⇥ `yes` |
| `FIX_SKIP` | 解析のあと、XMLの `<skip>` で囲んだ範囲（URL・外国語・漢文など）の語を、1つにまとめ直すか。`yes` か `no` | `FIX_SKIP` ⇥ `yes` |

> これらの3つは、解析を実行する人が**コマンドで指定した場合は、そちらが優先**されます。
> defに書いてあれば、実行時に毎回指定しなくて済みます。

---

## 3. 使える辞書の名前

`MECAB_DICS` には、次の名前だけが使えます。名前は**このとおり**（大文字・小文字も同じに）書いてください。

| 名前 | 辞書 | 名前 | 辞書 |
|---|---|---|---|
| `cwj` | 現代書き言葉 | `kinsei-bungo` | 近世文語 |
| `csj` | 現代話し言葉 | `chusei-kougo` | 中世口語 |
| `D-kansai` | 関西方言 | `chusei-bungo` | 中世文語 |
| `novel` | 近現代口語小説 | `chuko` | 中古和文 |
| `qkana` | 旧仮名口語 | `jodai` | 上代語 |
| `kindai-bungo` | 近代文語 | `waka` | 和歌 |
| `kinsei-edo` | 近世江戸口語 | `kanbunkei` | 漢文系 |
| `kinsei-kamigata` | 近世上方口語 | | |

これ以外の名前を書くと、解析が止まってエラーになります。
辞書の置き場所（パス）は、defには書きません。解析を実行する側で決まっています。

---

## 4. 設定ごとの説明

### ROOT_TAG_NAME（解析する範囲のタグ）

解析する範囲を囲むタグです。ふつうは、XMLの一番外側のタグです。次のようなXMLなら `sample` です。
XMLの内側にあるタグでもかまいません（その外側は解析しません）。同じファイルに複数あれば、それぞれを別の文書として解析します。

```xml
<sample sampleID="A001">
  <s>…</s>
</sample>
```

### FILE_NAME_SRC（ファイルの名前の取り方）

解析結果の各行の先頭に付く「どのファイルか」を表す名前を、どこから取るかを書きます。
上の例なら、`<sample>` タグの `sampleID` 属性（`A001`）を使うので、次のように書きます。

```
FILE_NAME_SRC	sample	sampleID
```

### CORPUS_NAME（コーパスの名前）

コーパスの名前を、def に直接書きます。

```
CORPUS_NAME	サンプルコーパス
```

- 出力フォルダ（`char.txt` や `morph.txt` と同じ場所）に `corpusName.txt`（UTF-16LE）ができ、コーパスの名前が1行書かれます。
- 名前に空白が入っていてもかまいません（設定名のあとの部分が、そのまま名前になります）。
- この行を書かなければ（`CORPUS_NAME_SRC` もなければ）、`corpusName.txt` は作られません。
- `CORPUS_NAME_SRC`（下）と同時には書けません。両方書くと、解析を始める前にエラーで止まります。

### CORPUS_NAME_SRC（コーパスの名前の取り方）

コーパスの名前がXMLに書いてあるときに、それをどこから取るかを書きます。書き方は `FILE_NAME_SRC` と同じです。
`<ocx:doc textID="…" corpusName="…">` なら、次のように書きます。

```
FILE_NAME_SRC	ocx:doc	textID
CORPUS_NAME_SRC	ocx:doc	corpusName
```

- 出力フォルダに `corpusName.txt`（UTF-16LE）ができ、コーパスの名前が1行書かれます。
- XMLファイルによって名前が違うときは、違う名前が1行ずつ並び、画面に `warning` が出ます。
- その属性がない（または空の）XMLファイルがあると、`corpus name not found` と出て止まります。
- この行を書かなければ（`CORPUS_NAME` もなければ）、`corpusName.txt` は作られません。

### EOS_TAG_NAMES（文の切れ目）

文の終わりを表すタグです。ここで区切って、1文ずつ解析します。
`</s>` で文が終わるなら、閉じタグなので `/s` と書きます。
`<eos/>` のような空のタグが切れ目なら、`/` を付けずに `eos` と書きます。
閉じタグと開きタグの両方を切れ目にしたいときは、`/s` と `s` を並べて書きます（`EOS_TAG_NAMES ⇥ /s ⇥ s`）。

### RUBY_TAG_NAMES（ルビ）

ルビのタグと、読みが入っている属性の組を書きます。
`<r rt="ふりがな">振仮名</r>` なら、次のように書きます。

```
RUBY_TAG_NAMES	r	rt
```

ルビが複数種類あるときは、組を続けて書きます（`r ⇥ rt ⇥ ruby ⇥ yomi` のように、タグ名と属性名を交互に）。

同じタグの、別の属性も並べられます。`<ocx:r rt="よみ" lrt="いみ">` の左側のふりがな（`lrt`）も取るなら、
`RUBY_TAG_NAMES ⇥ ocx:r ⇥ rt ⇥ ocx:r ⇥ lrt` と書きます。`ruby.txt` には、属性ごとに1行ずつ出ます（左右の区別は付きません）。
その属性がないタグ（`lrt` だけの `ocx:r` の `rt` など）は、行を作りません。

### NAMESPACE（名前空間でタグを見分ける）

ふつうは、def のタグ名は、XMLに書いてあるとおりに書きます（`<ocx:eos/>` なら `ocx:eos`、`<eos/>` なら `eos`）。
OCX Standard では、同じ要素を `<ocx:eos/>` とも、接頭辞を省略して `<eos/>` とも書けるので、
def に名前空間を書いておくと、どちらの書き方のXMLも、同じ def で解析できます。

```
NAMESPACE	ocx	https://openchj.github.io/ns/ocx
NAMESPACE	tei	http://www.tei-c.org/ns/1.0
```

- def の中のタグ名は、ここで決めた接頭辞で書きます（`ocx:eos`、`/tei:s`、`ocx:proc[norm=kata2hira]`）。
- XMLの側は、その名前空間の要素であれば、接頭辞が何であっても（省略してあっても）当てはまります。
- 名前空間が違う、同じ名前のタグには当てはまりません。
- `tags2.txt` には、XMLに書いてあるとおりのタグが出ます。

### CHAR_UNIT（文字の単位）

位置（`char.txt` などの開始・終了）を数える、文字の単位です。

| 値 | 意味 |
|---|---|
| `grapheme`（書かないときはこれ） | 書記素クラスタ。結合文字・異体字セレクタ・ZWJでつないだ絵文字は、前の字とまとめて1文字 |
| `codepoint` | コードポイント。結合文字（結合用濁点 U+3099 など）や異体字セレクタも、それぞれ1文字（OCX Standard 14.2） |

`codepoint` のときは、`KATA2HIRA_TAG_NAMES` の変換でも文字数が変わらないように、ヷ・ヸ・ヹ・ヺ はカタカナのまま残します
（ひらがなにすると、結合用濁点が付いて2文字になるため）。

### SUW_BOUNDARY_TAG_NAMES（必ず語が切れる場所）

行の途中で改行する資料などで、「この場所では語をつなげない」と指定します。
たとえば `<lb/>`（改行）の前後で語が切れてほしいなら、`lb` と書きます。
このタグがあると、前の部分と後ろの部分を別々に解析します。

### DIC2_TAG_NAMES（一部だけ別の辞書）

「このタグの内側だけ別の辞書を使いたい」ときに書きます。
たとえば、地の文は近世文語、会話文 `<speech>…</speech>` だけ口語の辞書にしたいなら、次のようにします。

```
MECAB_DICS	kinsei-bungo	kinsei-edo
DIC2_TAG_NAMES	speech
```

`MECAB_DICS` の2番目の辞書が、`DIC2_TAG_NAMES` のタグの内側で使われます（`DIC3_…` は3番目、`DIC4_…` は4番目）。
内側に文字を持つタグ（`<speech>…</speech>`）だけ指定できます。`<lb/>` のような空のタグは指定できません。

#### タグ名の指定（タグ名だけでなく、属性の条件も書けます）

`DIC2_TAG_NAMES` には、次のどの形でも書けます。タブで区切って、いくつでも並べられます。

| 書き方 | 意味 | 例 |
|---|---|---|
| `タグ名` | そのタグ | `speech` |
| `タグ名[属性名]` | その属性があるタグ（値は何でもよい） | `proc[dic]` |
| `タグ名[属性名=値]` | その属性が、その値になっているタグ | `proc[dic=Kindai-bungo]` |
| `タグ名[属性名=値][属性名=値]` | 条件を続けて書くと、**すべて**満たすタグ | `proc[dic=A][lang=ja]` |

たとえば、XMLに `<proc dic="Kindai-bungo">…</proc>` のように、**属性で辞書が書いてある**ときは、XMLを書き換えずに、次のように指定します。

```
MECAB_DICS	cwj	kindai-bungo	chuko	D-kansai
DIC2_TAG_NAMES	proc[dic=Kindai-bungo]
DIC3_TAG_NAMES	proc[dic=Chuko-wabun]
DIC4_TAG_NAMES	proc[dic=Kansai]
```

- **値の綴りは、XMLと同じにします。** XMLが `dic="Kansai"` なら、defも `Kansai` です（`D-Kansai` と書くと切り替わりません）。
- 辞書を切り替えるタグが入れ子になっているときは、**内側の指定が優先**です。内側のタグを閉じると、外側の辞書に戻ります。
  内側のタグに、def に書いていない値（`<proc dic="Gendai-written">` など）があれば、そこは主辞書（`MECAB_DICS` の1番目）に戻ります。
- 辞書を切り替えても、文の境界（`morph.txt` の `B`）にはなりません。`B` が付くのは、`EOS_TAG_NAMES` で区切った文の先頭だけです。
- 属性がない、または値が違うタグ（`<proc>`、`<proc dic="etc">` など）には、何も起きません。主辞書で解析されます。
- **主辞書に戻す値を、自分で決めることもできます。** `DIC1_TAG_NAMES ⇥ proc[dic=Gendai-written] ⇥ proc[dic=Gendai]` のように
  `DIC1_TAG_NAMES` を書くと、そこに書いた値だけが主辞書に戻します。このときは、def にない値（`<proc dic="etc">`）が内側にあっても、
  何も起きません（外側の辞書のまま。OCX Standard の「制限語彙にない値は、指定がない場合と同じ」）。
- `MECAB_DICS` に辞書をたくさん並べても、読み込むのは、XMLで実際に使った辞書だけです。
- 値に空白があるときは、`proc[name="a b"]` のように、引用符で囲めます。
- `[ ]` の閉じ忘れなど、書き方が正しくないと、解析を始める前にエラーで止まります。
- 辞書の番号（`DIC2` `DIC3` …）に対応する辞書が `MECAB_DICS` にないときも、解析を始める前にエラーで止まります。
  ただし、**辞書が1つだけのとき**は止まりません。`DIC2_…` 以降の指定を無視して、全体をその辞書で解析します（画面に `note` が出ます）。
- 同じ範囲に、複数の指定が当てはまるときは、番号の小さいほうの辞書を使います。
- 以前の `DIC2_ATTR`（タグ名・属性名・値をタブで区切る書き方）は、使えなくなりました。`DIC2_TAG_NAMES ⇥ proc[dic=値]` に書き換えてください。

### MECAB_DICS（辞書）

使う辞書を名前で書きます。1つなら `MECAB_DICS ⇥ csj`、2つなら `MECAB_DICS ⇥ kinsei-bungo ⇥ kinsei-edo`。
解析を実行する人が辞書を指定した場合は、そちらが使われます。

辞書は1つだけでもかまいません。そのとき、def に `DIC2_TAG_NAMES` などが残っていても、エラーにはならず、
全体がその1つの辞書で解析されます（`DIC2_…` の行を消したり、同じ辞書を2回書いたりする必要はありません）。

### NUMTRANS と NUM_TABLE（数の表記）

`NUMTRANS ⇥ yes` にすると、解析の前に、数の書き方（`二十` と `20`、`１，０００` など）を整える処理をします。
その結果として、どの文字が数にあたるかの一覧（`num-tbl.txt`）も作られます。
一覧は要らない場合は `NUM_TABLE ⇥ no` を書いてください。
書かなければ、`NUMTRANS` が `yes` のときだけ一覧が作られます。


### KATA2HIRA_TAG_NAMES（カタカナをひらがなに）

「このタグの内側の全角カタカナを、ひらがなに直して解析したい」ときに書きます。書き方は `DIC2_TAG_NAMES` と同じ（タグ名の指定）です。
たとえば、XMLに `<proc norm="kata2hira">…</proc>` と書いてあるなら、次のようにします。

```
KATA2HIRA_TAG_NAMES	proc[norm=kata2hira]
```

- ひらがなに直るのは、`ア→あ`、`ヴ→ゔ`、`ヽ→ゝ`、`ヿ→𛄣`（U+1B123）など、全角カタカナです。ルビの親文字も同じです。`rt` に書いた読みは変わりません。
- 直したあとも、文字の数は変わりません（`ヷ` は `わ` と結合濁点で、1文字のままです）。
- `char.txt` には、ひらがなに直した文字が書かれます。`tags2.txt` には、XMLのタグがそのまま書かれます。
- 以前の `KATA2HIRA_ATTR` は、使えなくなりました。`KATA2HIRA_TAG_NAMES ⇥ proc[norm=値]` に書き換えてください。
- `<proc dic="Kansai" norm="kata2hira">` のように、辞書の切り替えと仮名の変換の両方が書いてあってもかまいません。

#### 内側で取り消す（norm="none"）

`KATA2HIRA_TAG_NAMES` のタグの内側に、同じタグで、属性の値が `none` のもの（`<proc norm="none">…</proc>`）があれば、
その内側は、カタカナのまま解析されます（OCX Standard の `norm="none"`）。def に書き足すものはありません。

- 取り消した内側に、もう一度 `<proc norm="kata2hira">` があれば、そこはまた、ひらがなに直ります（内側の指定が優先）。
- 辞書は変わりません。`<proc norm="none">` に `dic` がなければ、外側の辞書のまま解析されます。
- `<skip>`（`<ocx:skip>`）の内側も、カタカナのまま残ります（解析しない範囲には、外側の指定をかけません）。

### FIX_SKIP（URL・外国語などをまとめる）

XMLで、解析しない（細かく分けたくない）範囲を `<skip>` で囲んでおくと、解析したあとに、その範囲の語をまとめ直します。

```xml
<skip tokenize="single" pos="uri">http://example.com/</skip>
<skip tokenize="space" pos="foreign">Hello world</skip>
```

| 属性 | 意味 |
|---|---|
| `tokenize="single"` | 範囲全体を1つの語にする |
| `tokenize="space"` | 空白と句読点で区切り、そのあいだを1語ずつにする |
| `pos="…"` | まとめた語の品詞。`uri` は「URL」、`kanbun` は「漢文」、`foreign` は「外国語」、`code` は「コード」、`other` は「その他」。これ以外の値は、警告を出して、その値をそのまま品詞にする |

`<ocx:skip>` でもかまいません。まとめたあと、語の番号（`morph.txt` の2列目）は 10, 20, 30… に振り直されます。

#### 属性がない、または値が語彙にない `<skip>` は、既定の値でまとめ、警告が出ます

`tokenize` がない（または `single` でも `space` でもない）ときは `single`、`pos` がない（または空の）ときは `other` として、
まとめます（OCX Standard 14.1）。`pos` が `kanbun` `foreign` `uri` `code` `other` のどれでもないときは、
その値をそのまま品詞にして、警告を出します。解析は止まらず、**どの文書の、どの位置の、どんなタグか**が、次のように表示されます。

```
[WARN] fixskip: 無視した、または気になる <skip> が 2 件あります
    PB121_00037 位置120: <skip tokenize="single">（pos 属性がない（または空）です。other として扱います）
    PB121_00037 位置300: <skip pos="uri">（tokenize 属性がありません。single として扱います）
```

次のものは、これまでどおり、まとめずに警告を出します。

| 警告の理由 | 直し方 |
|---|---|
| 閉じタグ `</skip>` がない／開きタグのない `</skip>` がある | `<skip>` と `</skip>` を対にする |
| 閉じる前に、次の `<skip>` が始まっている | `<skip>` を入れ子にしない |
| 中身のない `<skip …/>` | 囲みたい範囲を `<skip>…</skip>` で囲む |

警告は、表示される件数に上限（20件）があり、残りは「他 n 件」とまとめられます。

---

## 5. そのまま使える例

### 例1: 近世文語の資料（改行 `lb` で語を切る）

```
ROOT_TAG_NAME	sample
FILE_NAME_SRC	sample	sampleID
RUBY_TAG_NAMES	r	rt
EOS_TAG_NAMES	/s
SUW_BOUNDARY_TAG_NAMES	lb
MECAB_DICS	kinsei-bungo
```

### 例2: 数の表記を整えて解析する（口語・話しことば）

```
ROOT_TAG_NAME	sample
FILE_NAME_SRC	sample	sampleID
EOS_TAG_NAMES	/post
SUW_BOUNDARY_TAG_NAMES	lb
MECAB_DICS	csj
NUMTRANS	yes
```

### 例3: 地の文と会話文で辞書を変える

```
ROOT_TAG_NAME	doc
FILE_NAME_SRC	doc	docID
EOS_TAG_NAMES	/s
DIC2_TAG_NAMES	speech
MECAB_DICS	kindai-bungo	novel
```

### 例4: OCX Standard のXML

OCX Standard の文書は、[xml2db_ocx-standard.def](sample/xml2db_ocx-standard.def) を
そのまま使えます（リンクを右クリックして保存してください）。要点は次のとおりです（辞書の行は、ここでは3つに省略しています）。

```
NAMESPACE	ocx	https://openchj.github.io/ns/ocx
NAMESPACE	tei	http://www.tei-c.org/ns/1.0
ROOT_TAG_NAME	ocx:doc
FILE_NAME_SRC	ocx:doc	textID
CORPUS_NAME_SRC	ocx:doc	corpusName
CHAR_UNIT	codepoint
EOS_TAG_NAMES	ocx:eos	/tei:s
RUBY_TAG_NAMES	ocx:r	rt
FIX_SKIP	yes
MECAB_DICS	cwj	kindai-bungo	chuko
DIC1_TAG_NAMES	ocx:proc[dic=Gendai-written]	ocx:proc[dic=Gendai]
DIC2_TAG_NAMES	ocx:proc[dic=Kindai-bungo]
DIC3_TAG_NAMES	ocx:proc[dic=Chuko-wabun]
KATA2HIRA_TAG_NAMES	ocx:proc[norm=kata2hira]
```

- 解析するのは `ocx:doc` の内側だけです。`ocx:doc` は、TEI や XHTML の文書の中にあってもかまいません。
  1つのファイルに `ocx:doc` が複数あれば、それぞれを別の文書として解析します（位置は、文書ごとに先頭から数えます）。
  同じファイルの中で `textID` が重なっていると、エラーで止まります。
- 接頭辞を省略したXML（`<doc xmlns="https://openchj.github.io/ns/ocx">`、`<eos/>`）も、同じ def で解析できます。
- `tei:s` の終わりの直前に `ocx:eos` があっても、文の境界は1つです。
- `<ocx:proc norm="none">` は、def に書かなくても働きます。
- 資料の全体を別の辞書で解析するときは、def を変えずに、XMLの全体を `<ocx:proc dic="…">` で囲みます。
- `ocx:odoriji`・`ocx:vMark`・`ocx:corr`・`ocx:warigaki` と TEI の要素は、def に書かなくてかまいません
  （タグを無視して、要素内容を本文として解析します）。

---

## 6. よくある間違いとエラー

| こんなとき | 起きること | 直し方 |
|---|---|---|
| 設定名のつづりを間違えた（`DIC2_TAG_NAME` など） | 知らない設定の行は読まれず、必須の設定なら `… is not defined !` と出る（`DIC2_…` で始まる場合は `unknown setting` と出て止まる） | 設定名を、一覧のとおりに直す |
| 必須の設定（`ROOT_TAG_NAME` など）を書き忘れた | `ROOT_TAG_NAME is not defined !` のように出て止まる | 書き足す |
| `MECAB_DICS` に一覧にない名前を書いた | `unknown dictionary name: … (allowed: …)` と出て止まる | 3章の名前に直す |
| `NUMTRANS` `NUM_TABLE` `FIX_SKIP` に `yes`/`no` 以外を書いた | `… must be yes or no` と出て止まる | `yes` か `no` にする |
| 辞書が defにも、実行時の指定にも無い | 「辞書がありません」と出て止まる | `MECAB_DICS` を書く |
| `ROOT_TAG_NAME` のタグが、XMLにない | `root tag <…> not found in ファイル名` と出て止まる | def のタグ名（接頭辞も）を、XMLに合わせる。OCX Standard なら `NAMESPACE` を書く |
| `FILE_NAME_SRC` の属性が、XMLにない（または空） | `file name not found: … in ファイル名` と出て止まる | def のタグ名・属性名か、そのXMLファイルを直す |
| 1つのファイルの中で、文書の名前（`textID` など）が重なっている | `… appears more than once in ファイル名` と出て止まる | XMLの名前を、重ならないように直す |
| `CHAR_UNIT` に `grapheme` `codepoint` 以外を書いた | `CHAR_UNIT must be grapheme or codepoint` と出て止まる | どちらかにする |
| `NAMESPACE` に、接頭辞かURIのどちらかしか書いていない | `NAMESPACE needs a prefix and a namespace URI !` と出て止まる | `NAMESPACE ⇥ 接頭辞 ⇥ URI` の形にする |
| `CORPUS_NAME` と `CORPUS_NAME_SRC` を両方書いた | `CORPUS_NAME and CORPUS_NAME_SRC cannot be used together !` と出て止まる | どちらか一方にする |
| `CORPUS_NAME_SRC` に、タグ名か属性名のどちらかしか書いていない | `CORPUS_NAME_SRC needs a tag name and an attribute name !` と出て止まる | `CORPUS_NAME_SRC ⇥ タグ名 ⇥ 属性名` の形にする |
| `CORPUS_NAME_SRC` のタグや属性が、XMLにない（または空） | `corpus name not found: … in ファイル名` と出て止まる | def のタグ名・属性名か、そのXMLファイルを直す |
| `DIC2_TAG_NAMES` を2回書いた | `DIC2_TAG_NAMES is already defined !` と出る | 1行にまとめ、指定をタブで並べる |
| `DIC2_TAG_NAMES ⇥ proc[dic` のように `[ ]` を閉じ忘れた | `bad tag specification: …` と出て止まる | `proc[dic=値]` の形に直す |
| `DIC2_ATTR` / `KATA2HIRA_ATTR` を書いた | `… is no longer supported: use …` と出て止まる | `DIC2_TAG_NAMES ⇥ proc[dic=値]`、`KATA2HIRA_TAG_NAMES ⇥ proc[norm=値]` に書き換える |
| `RUBY_TAG_NAMES` の値が奇数個 | 「Tag name or attribute name … is not exist」と出る | タグ名と属性名を必ず組にする |
| タグ名の `/` を付け忘れた／付けすぎた | 文や語が思った場所で切れない | 閉じタグ（`</s>`）なら `/s`、開きタグ・空タグ（`<lb/>`）なら `lb` |

迷ったときは、例1〜4のどれかをコピーして、タグ名と属性名を自分のXMLに合わせて書き換えるのがいちばん確実です。
