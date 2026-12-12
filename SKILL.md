---
name: pdf-to-ir-html
description: PDF を、Anki のアドオン Paragraph-Based Incremental Reading（メニューは PBIR）で取り込める HTML 1 ファイルに変換する手順。スキャン（OCR の文字あり・なし、OCR が正確・不正確）、複数の言語と用字、図・画像・グラフ・表・樹形図・数式、2 段組を含む PDF に使う。「PDF を IR に入れたい」「この PDF を IR で読めるようにして」「この論文を IR に取り込めるようにして」と言われたとき、PDF の記事や論文や本の章を PBIR → Import で取り込みたいときに使う。このアドオンと関係の無い PDF の変換には使わない。
---

# PDF を Paragraph-Based Incremental Reading 用の HTML にする

PDF から、アドオン Paragraph-Based Incremental Reading が取り込める HTML ファイルを 1 本作る。利用者はそれを PBIR → Import ... → Choose File で選んで取り込む。
文字はテキストレイヤか OCR の結果を下書きにし、構造（段落、見出し、読む順、図、表、数式、脚注、言語）は Claude が決める。

## この HTML が利用者にとって何か

利用者は、この HTML を PDF の代わりに読む。取り込むと段落が 1 枚ずつカードになり、利用者はそれを 1 日に何枚かずつ、
何か月もかけて読んで覚える。そのあいだ PDF は開かない。だから、HTML に無いものは利用者にとって文書に無い。
抜けていても、利用者には抜けたことに気づく手がかりが無い。抜けた字や印は、そのまま誤りとして覚えられる。

利用者が渡したのは、著者の書いた本文を読むためのもの。本文は、著者が読者に向けて印刷したものの全部で、
語と字の一つ一つと、字に付いた印（斜体、太字、下線、上線、取り消し線、傍点、上付きと下付き、ルビ、小型大文字など）を含む。
印は文の一部で、どの言語でも意味を担う（強調、書名、例文の語、発音、訂正、注の合印）。どの印に意味があるかは著者が決めている。
変換する側が決めることではない。だから、印刷されている印は、何の印か分からなくても全部写す。

本文でないものは書かない。柱（毎ページに出る誌名、章題、著者名）、ページ番号、トンボ、スキャンの汚れ、前の持ち主の書き込み
（余白のメモ、手で引いた線、マーカー）は、著者が読者に向けて印刷したものではない。

取り込みで残る形の範囲は、どう書くかを決めるもので、書くかどうかを決めるものではない。HTML の要素で書ける印は要素で書き、
要素の無い印は取り込みが残す style で書く（`references/markup.md` の 12）。どちらでも描けないもの（Anki が枠を描かない数式など）
は画像にする（`references/figures-tables-math.md` の 8）。
本文の一部を書かずに済ませてよいかを、利用者に聞かない。利用者は本文の全部を頼んでいて、そこに選ぶことは無い。
読めない字だけは推測で埋めずに目印を付ける（markup.md の 11）。終わったら、読めなかった箇所と、画像にした箇所を伝える。

トークンを使うのは、画像を見ることと、文字を書き直すこと。文字の正しいデジタルのページでは、下書きの文字を打ち直さずに使い、
構造と印だけを直す。下書きは字だけを持ち、字に付いた印を一つも持たない（斜体も太字も無い）。印はページの画像で見つけ、
拡大して、どの字に掛かっているかを確かめてから書く。だから、どのページも画像を見る。省いてよいのは、文字の正しいページの字を
打ち直すことだけ。手のかかるページの手順は `references/complex-pages.md` にあり、そういうページがあるときだけ読む。

## 出力の形

出力は、アドオンの取り込みが何も外さず、形も変えない HTML にする。取り込みで外れる書き方をすると、書いたものが利用者に届かない。
理由と細かい規則は `references/markup.md` と `references/figures-tables-math.md`。

- アドオンは取り込む HTML のファイルを Mozilla Readability に通して本文を取り出し、題を h1 として前に置いてから、
  文書の直下の p とリスト（ul, ol, dl）を 1 個ずつカードにする。リストは項目ごとでなく全体で 1 枚。見出し（h1〜h6）、pre、blockquote（中の p も）、図、表はカードにならない。
  見出しを p で書くと、見出しがカードになる。見出しは必ず h1〜h6 で書く。
  本文の段落は p。脚注と章末や巻末の注は aside.pdf-footnote の中の p で書く。assemble.py が注を、合印（本文の `<sup>`）のある
  段落のすぐ後へ移し、aside を外して本文の段落と並べる（注 1 件が 1 枚のカードになる）。注の p には data-pdf-footnote を付け、
  アドオンと Pilcrow はそれを本文より小さく字下げして出す（markup.md の 9）。
  題の周りの著者や日付は `<p>` で 1 行ずつ書く（カードになる）。
  文献の一覧（References、Bibliography、参考文献など）は、見出しを h2〜h6、文献を 1 件ずつリストの `<li>` で書き、そのリストを
  `<blockquote>` で囲む。文書に残って表示されるが、カードにならない（markup.md の 5）。
- 取り込みは class と、Readability が表示用とする属性（table の border など）を外す。style も外すが、字に付いた印の性質
  （text-decoration、text-emphasis、font-variant-caps）は残す（markup.md の 12）。だから style にはこの性質だけを書く。
  本文全体の書体、色、字の大きさ、表の罫線は版の体裁で、本文ではないので写さない。class を書くのは aside.pdf-footnote（assemble.py が外す）だけ。
  印刷どおりに番号を書いたリストは `type="none"` でブラウザの番号を消す（type は取り込みで残る。markup.md の 5）。
- 画像は data URI で HTML の中に入れる。数式は TeX で書き、assemble.py が MathML にする。
- 段落が離れた所の図、表、式、節、脚注を名前で指していれば（"Figure 3" など）、その語句を行き先へのリンク
  （`<a href="#fig3">` と、行き先の `id="fig3"`）にする。学習画面でリンクを押すと行き先まで動く。行き先から戻るリンクは書かない
  （markup.md の 13）。
- 出力は、先頭の `<title>` 1 行と `<article lang="…">` 1 個（`<html>`, `<head>`, `<body>` は書かない）。`<title>` には文書の題（article の `<h1>` の文字から注の合印の `<sup>` を除いたもの）を書く（手順 6）。
  理由: アドオンの import.js は Readability の `article.title` を h1 として本文の前に置く。Readability は題を `<title>` から取り、`<title>` が無いと
  `<h1>` が 1 個なら h1 の文字を使うが、それが空白で区切って 4 語以下なら捨てて空の題に戻る（空白の無い日本語の題は 1 語と数える）。題が空だと
  import.js は h1 を置かず、Readability は記事の h1 を h2 に替えるので、題が題として出ない。`<title>` があればこの戻り先が題になる。各ページの最初の要素の中に、そのページの番号を持つ空の
  `<span data-pdf-page="N" data-page-label="印刷されたページ番号">` を入れる（assemble.py がする）。
  この span は表示に出ず、どの文がどのページから来たかを残す。段落の間には入れない
  （入れると、そこにカードでないブロックができ、アドオンの PBIR → Merge Previous / Merge Next が使えなくなる）。

## 用意

このスキルは Anki にもアドオンにも頼らない。macOS でも Linux でも、Claude Code でも claude.ai でも動く。

- `S` はこの SKILL.md のあるフォルダの `scripts`（Claude Code では `${CLAUDE_SKILL_DIR}/scripts`）。
- 最初に `python3 $S/setup.py` を動かす。最後の行の `PY=…` が、以後のスクリプトを動かす Python（`PY`）。
  poppler が無いと動かない（setup.py が入れ方を示す。入れられなければ止める）。
  数式があれば node が要る。tesseract（スキャン）、gs（図の候補）、プレビューの画像（`--render`）は無くても進められる。
- 作業フォルダ `WORK` は書き込める一時の場所に `<PDF の名前>-ir/` として作る（Claude Code ならセッションの scratchpad、
  無ければ `/tmp` の下）。
- 出力は、利用者が別に指定しなければ PDF と同じフォルダの `<PDF の名前>.html`。そこに書けない環境
  （claude.ai では `/mnt/user-data/outputs`）では出力用のフォルダに書いて、ファイルとして渡す。
  同じ名前のファイルがあれば、上書きしてよいか聞く。

## 手順

### 1 下調べ

```
$PY $S/prepare.py PDF WORK
```

ページごとの種類（kind）、段組、画像の数（imgs）、数学用の文字の数（math）、用字を表にし、4 ページずつを 1 枚にした一覧の画像
`pages/sheet-NN.png` を作る。下調べでは、1 ページずつの画像ではなく、この一覧を見る。

- kind: `digital`（ふつうの文字）、`scan-ocr`（スキャンに OCR の文字）、`scan-text`（スキャンに別の方法の文字）、
  `scan`（画像だけ）、`no-text`（文字も大きな画像も無い）。
- 各ページを「簡単なページ」と「手のかかるページ」に分ける。簡単なページは、kind が `digital` で（表に `text only?` と出る）、
  一覧の画像で図、写真、グラフ、表、数式が見えないページ。それ以外は手のかかるページで、`references/complex-pages.md` に従う。
- 文書の主な言語を決める（手順 4 の `--lang`）。

### 2 簡単なページ: 下書きを清書としてその場で直す

```
$PY $S/draft.py WORK --pages 1-6 --frag
```

`draft/pNNNN.html` と同じものが `frag/pNNNN.html` にできる。`frag/pNNNN.html` を読み、書き直さずに、要るところだけを直す
（Claude Code なら Edit、ほかでも部分だけを書き換える道具）。文字はテキストレイヤのものなので打ち直さない。規則は `references/markup.md`。

- 字に付いた印: ページの画像 `pages/pNNNN.png` を見て、斜体、太字、下線、上線、取り消し線、傍点、上付きと下付き、ルビ、
  小型大文字など、字に付いた印を探す。印のある行は拡大し（`$PY $S/crop.py WORK N --box x0,y0,x1,y1 --zoom`。
  座標は下書きの `data-box`）、印が掛かっている字を確かめて、markup.md の 12 の形で書く。印は下書きに無いので、
  画像を見ないと全部抜ける。
- 見出し: draft.py が字の大きさと太字から見出しを見つけ、`<h1>`〜`<h6>` にしてある（いちばん大きい字の見出しが 1 つだけなら h1、
  ほかは大きさの順に h2 から）。一覧の画像と見比べて、見出しなのに `<p>` のものを `<h2>` などに直し、見出しでないのに
  `<h…>` のもの（題の周りの著者の行など）を直す。題の周りの著者や日付は `<p>` にする。
- 下書きのコメントを見て直す: `<!--cont?-->`（前の段落の続き。前の段落とつなぐ）、`<!--hy?-->`（行末のハイフン。残すか取るか）、
  `<!--lang? …-->`（`lang` を付ける）、`dir="rtl"`。`<!-- furniture: … -->`（柱とページ番号）は何もしなくてよい。
- 前のページから続く段落の先頭に `data-pdf-cont`、脚注は aside（ページの下に書いたままでよい。markup.md の 9）、箇条書きは ol/ul の li にする。
  章末や巻末の注も 1 件ずつ aside にし、`data-pdf-chapter` で章の見出しの `id` を指す。合印の無い注（「p. 34」で引く注）は
  `<p data-pdf-footnote>` にする（markup.md の 9）。
- 文献の一覧は、下書きでは 1 件ずつ `<p>` になっている。1 件ずつ `<li>` に直し、リストを `<blockquote>` で囲む
  （次のページへ続くときの書き方も markup.md の 5）。
- 離れた所の図、表、式、節、注を指す語句をリンクにし、行き先に `id` を付ける（markup.md の 13）。行き先がまだ書いていないページに
  あるときは、`id` を先に決めて（`fig3` など）、そのページを書くときに付ける。
- 照合（compare.py）は要らない（文字を写しただけなので）。

### 3 手のかかるページ

`references/complex-pages.md` を読み、それに従う（OCR、拡大して読む、図の切り出し、数式、照合）。

### 4 組み立て

```
$PY $S/assemble.py WORK OUT.html --lang en
```

誤り（TeX の誤り、段落の中のブロック、figure の外の img、行き先の無いリンクなど）があれば一覧を出して止まる。`frag/` を直して組み立て直す。

### 5 点検

```
$PY $S/check.py OUT.html --work WORK
```

アドオンの取り込みの規則の写し（`scripts/ir_rules.py`）に通してカードを数え、警告を出す。

- 警告を一つずつ確かめる。「a heading became a card」と「looks like a heading」は、見出しがカードになっている警告なので、
  見出しなら必ず `<h1>`〜`<h6>` に直す。「the list of references is cards」は、文献の一覧がカードになっている警告なので、
  markup.md の 5 の形に直す。「removed on import」と「removed or changed on import」の誤りは、取り込みで外れるか形が変わるものを書いたという意味なので、
  `frag/` から消すか書き方を替える。ほかに、短すぎるカード、同じ文のカード、続きらしいカード、どのカードにも入らない文字、
  言語と向きの属性の不足など。
  カードの一覧 `WORK/check/cards.txt` は、警告のあるページのところだけ見ればよい。
- テキストレイヤの語のうち出力に入った割合が低いページは、抜けを探す。
- `visual check: worth doing …` と出たときだけ、`python3 $S/setup.py --render` のあと `--render` を付けて動かし、
  `WORK/check/preview-NN.png` で数式、表、図、右から左の文字、字に付いた印をページの画像と見比べる。`not needed` なら画像は作らない。
- 直すときは `frag/` を直し、手順 4 からやり直す。出力の HTML を直接直さない。

### 6 題を `<title>` に入れる

assemble.py は `<article>` だけを書くので、点検が済んだあとで、出力の先頭に `<title>` を足す（理由は「出力の形」）。
文字は article の最初の `<h1>` の文字から、注の合印の `<sup>`（`data-pdf-footnote` の注の先頭の合印と同じ文字のものと、
注へのリンクの `<sup>`）を除いたものにする。合印は題の文字ではなく、`<title>` に入ると題の終わりに「*」や「1」が付く。
合印でない `<sup>`（`m<sup>2</sup>` など）は残す。

ただし題に「: 」があるとき、Readability は h1 か h2 の文字（textContent）が `<title>` とまったく同じでなければ「: 」の前を切ることがある
（「: 」の後ろが 5 語以上で、前が 5 語以下のとき）。合印を除くと切られるときだけ、スクリプトは合印を含めた h1 の文字をそのまま `<title>` にして
NOTE を出す。そのときは題の終わりに合印が付くことを利用者に伝える。h1 の中に空白や改行の続きがあると同じ文字にできないので、スクリプトは止まる。
frag/ の h1 を 1 行にして、手順 4 からやり直す。

```
python3 -I - OUT.html <<'EOF'
import sys, re, html
p = sys.argv[1]; s = open(p, encoding='utf-8').read()
h = re.search(r'<h1\b[^>]*>(.*?)</h1>', s, re.S).group(1)
text = lambda x: html.unescape(re.sub(r'<[^>]+>', '', x))
squash = lambda x: re.sub(r'[ \t\n\f\r]+', ' ', x).strip()   # document.title と同じ空白の詰め方
marks = set(re.findall(r'<p\b[^>]*data-pdf-footnote[^>]*>\s*<sup\b[^>]*>(.*?)</sup>', s, re.S))
def drop(m):   # 注の合印の <sup> だけを外す（m<sup>2</sup> などは残す）
    return '' if 'href="#' in m.group(0) or m.group(1) in marks else m.group(0)
t = squash(text(re.sub(r'<sup\b[^>]*>(.*?)</sup>', drop, h, flags=re.S)))
raw = text(h).strip()   # h1 の textContent
def readability(o):   # Readability の _getArticleTitle の「: 」の枝（同じ文字の h1 が無いとき）
    wc = lambda x: len(re.split(r'\s+', x))
    c = o[o.rindex(':') + 1:]
    if wc(c) < 3: c = o[o.index(':') + 1:]
    elif wc(o[:o.index(':')]) > 5: c = o
    c = re.sub(r'\s{2,}', ' ', c.strip())
    return o if wc(c) <= 4 else c
if ': ' in t and not re.search(r' [|\-\\/>»] ', t) and t != raw and readability(t) != t:
    if squash(raw) != raw:
        sys.exit('h1 に空白や改行の続きがある: frag/ の h1 を 1 行にして、手順 4 からやり直す')
    t = raw
    print('NOTE: 合印を外すと Readability が「: 」の前を切るので、h1 の文字のまま（合印も含めて）<title> に入れた')
open(p, 'w', encoding='utf-8').write('<title>' + html.escape(t, quote=False) + '</title>\n' + s)
print(t)
EOF
```

- check.py には Readability が無いので、`<title>` を足したあとに動かすと、`<title>` を「p.None」のカード 1 枚と数える。
  実際の取り込みでは `<title>` は head に入り、カードにならない。check.py は `<title>` を足す前に動かす。
- 題に「 | 」「 - 」「 / 」「 > 」「 » 」（前後に空白のある区切り）があると、Readability は題の一部を切る。そのときは利用者に伝える。
- 手順 4 からやり直したときは、この手順もやり直す（assemble.py の出力には `<title>` が無い）。

## してはいけないこと

- 読めない文字を推測で埋める。読めた部分だけで式や語を作る。
- 本文を要約する、言い換える、並べ替える、補う。誤植を直す。
- 本文の字や印を書かずに済ませる。書かずに済ませてよいかを利用者に聞く。
- 図の中の文字（目盛り、凡例、節点のラベル）を段落にする。
- 出力の HTML を手で直す（直すのは `frag/`）。
- プレビューや、ほかの環境で確かめたことを、実機の Anki で確かめたと書く。
