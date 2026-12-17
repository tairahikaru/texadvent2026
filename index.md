---
title: 雪だるまを LaTeX に閉じ込める方法
description: |
  任意雪だるまを LaTeX で手軽に持ち運ぼう
author: tairahikaru
lang: ja
date: 2026-12-15
lastmodified: 2026-12-18
source: https://github.com/tairahikaru/texadvent2026/blob/main/index.md
license: https://creativecommons.org/licenses/by-sa/4.0/
comment: https://github.com/tairahikaru/texadvent2026/issues/1
layout: mylayout
tag: LaTeX, snowman
documentclass: bxjsarticle
classoption: pandoc
toc: true
colorlinks: true
header-includes: |
  \usepackage{newunicodechar,xparse}
  \newunicodechar{⟨}{\meta}
  \NewDocumentCommand\meta{u{⟩}}{$\langle\mbox{#1}\rangle$}
---

{% raw %}

これは、『[TeX ＆ LaTeX Advent Calendar 2026](https://adventar.org/calendars/13419)』の 15 日目の記事です。
昨日は hidaruma さんの、「[BPIL の適用が効果的な箇所とそうでない箇所](https://zenn.dev/docs_and_markup/articles/69510d0eb1f203)」でした。
16 日は清水　団 Dan Shimizu さんの「[Rust 製 TeX「texres」v0.7.10 で LuaTeX-ja が使えるようになった：日本語の文書をもう一度確かめる](https://zenn.dev/dannchu/articles/texres-v0710-luatexja)」です。

# LaTeX で雪だるまを出す方法

8 日目の記事は、ZR さんによる「[むかしの LaTeX で☃の絵を貼る方法](https://qiita.com/zr_tex8r/items/b0e9bdf9881093a74f7d)」でした。
それによると、LaTeX で雪だるまを出すのはとってもカンタンです。scsnowman パッケージを使えばよいですね：

```latex
%#!pdflatex
\documentclass{article}
\usepackage{tikzlings}
\begin{document}
\begin{tikzpicture}
  \snowman[tophat,3D]
\end{tikzpicture}
\end{document}
```

![パッケージを利用した雪だるま](pkg.jpg)

素敵な雪だるまが出力されました。

# scsnowman パッケージを持ち運ぼう

お使いの LaTeX 環境によっては、次のようなエラーになるかもしれません：

```latex
! LaTeX Error: File `scsnowman.sty' not found.

Type X to quit or <RETURN> to proceed,
or enter new name. (Default extension: sty)

Enter file name:
```

このメッセージは、scsnowman パッケージがお使いの環境にインストールされていないことを意味しています。
scsnowman パッケージは TeX Live を scheme-full でインストールしていない場合、collection-latexextra や collection-pictures などを入れておくか、明示的にインストールしなければ使えません。

このような場合には、たとえば、scsnowman パッケージをソースファイルと同じフォルダに置くという方法が考えられます。
[scsnowman パッケージのリポジトリ](https://github.com/aminophen/scsnowman)から、scsnowman.sty、sctkzsym-base.sty、scsnowman-normal.def を持ってくればよいですね。
フロッピーディスクなどで LaTeX ファイルを持ち歩くときは、scsnowman パッケージも一緒に入れておくと安心です。

# 1 つのファイルにして持ち運ぼう

scsnowman パッケージすべてと LaTeX ソースを持ち運ぶとなると、少なくとも 4 つのファイルを持ち運ぶことになります。これでは、少々取り回しに不便です。
場合によっては、どうしても 1 つの LaTeX ファイルにまとめたいということもあると思います。

そのような場合は、`filecontents` 環境が使えます。
`filecontents` 環境は、次のように使います：

```latex
\begin{filecontents}{output.ext}
contents
\end{filecontents}
```

これにより、ファイル `output.ext` がその中身を filecontents 環境の中身とするファイルとして書き出されます。同名のファイルがすでにある場合には上書きしません。上書きをしたいのであれば、オプション引数をつけて
```latex
\begin{filecontents}[overwrite]{\jobname-1.pdf}
```
としてください。また、filecontents 環境はこのまま使うと余計なヘッダを一緒に書き出します。TeX ファイルを書き出す時であれば概ね問題はありませんが、`noheader` オプションをつけるか、`*` をつけた `filecontents*` 環境を用いた方が無難でしょう。以降では後者の方法を用います。

これを用いて、LaTeX ファイルの先頭に
```latex
\begin{filecontents*}{scsnowman.sty}
ここにscsnowman.styの中身を入れる。
\end{filecontents}
```
といった部分を設ければよいですね。ライセンスに注意してください。filecontents 環境は、そのファイルを LaTeX ファイルで使うより先に実行される必要があることに気をつけてください。

# お気に入りの雪だるまを貼る方法

さて、先にあげた方法は、scsnowman など LaTeX パッケージで実現されている雪だるまに対しては使えますが、中には AI で生成した雪だるまがお気に入りだという方もいるでしょう。
これについてもやはり、「[むかしの LaTeX で☃の絵を貼る方法](https://qiita.com/zr_tex8r/items/b0e9bdf9881093a74f7d)」が参考になるでしょう。
たとえば `ocean_wave_splash.jpg` という名前の雪だるまの画像ファイルがあれば、次のようにすればよいですね。

```latex
%#!pdflatex
\documentclass{article}
\usepackage{graphicx}
\begin{document}
\begin{figure}[p]
  \includegraphics[width=\textwidth]{ocean_wave_splash.jpg}
  \caption{A snowman generated with GPT Image 2.5}
\end{figure}
\end{document}
```

![画像を読み込んだ雪だるま](ocean_wave_splash_output.jpg)

よい感じです。

# お気に入りの雪だるまを持ち運ぼう

雪だるまを画像に閉じ込めた場合でも、問題はやはり、いかにして持ち運ぶかということになるでしょう。この場合、LaTeX ファイルと画像ファイルの少なくとも 2 つを持ち歩かなければいけません。
なんとかして 1 つのファイルに閉じ込めることはできないでしょうか。

パッケージの場合のように、filecontents 環境を使いたくなるかもしれませんが、TeX の仕様により、バイナリファイルには使えません。テキストファイルであれば概ねなんとかなるのですが。

ところで「[むかしの LaTeX で☃の絵を貼る方法](https://qiita.com/zr_tex8r/items/b0e9bdf9881093a74f7d)」によると、かつての LaTeX ユーザは、雪だるまを貼るのに EPS 形式を使っていたそうです。実はこの節で紹介しようとしているのはこの方法です。
画像をテキストファイルにしたいのであれば、EPS 形式への変換を利用することが、手軽な選択肢として考えられます。

TeX Live をインストールした際、運がよければ [Ghostscript](https://www.ghostscript.com/) もインストールされているかもしれません。これを使って standalone クラスで画像を PDF にして、PDF を Ghostscript の `pdf2eps` で EPS 形式にするという方法もありますが、それよりも [ImageMagick](https://imagemagick.org/) を利用した方が簡単でしょう：

```sh
$ magick input.jpg -resize '250x250>' output.eps
```

なお、EPS 形式にするとファイルが大きくなるため、例示コードのサイズを抑えるために `-resize '250x250>'` をつけています。

こうして作った EPS 画像の中身を、filecontents 環境に入れればよいですね：

```latex
%#!pdflatex
\begin{filecontents*}{\jobname-1.eps}
ここに EPS（snowman_mount_fuji_woodblock.eps）の中身を入れる。
\end{filecontents*}
\documentclass{article}
\usepackage{graphicx}
\begin{document}
\begin{figure}[p]
  \includegraphics[width=\textwidth]{\jobname-1.eps}
  \caption{A snowman generated with GPT Image 2.5}
  % 生成にあたって、『冨嶽三十六景 凱風快晴』の画像を入力し、雰囲気を寄せるよう指示を出しています。
\end{figure}
\end{document}
```

ファイル全体は長いので[リポジトリ](https://github.com/tairahikaru/texadvent2026/tree/main/_includes/snowman_mount_fuji_woodblock.tex)で見てください。

![EPS 利用した雪だるま](snowman_mount_fuji_woodblock_output.jpg)

もう一工夫しましょう。このままだとファイル先頭の数千行が EPS の filecontents 環境で占められ、内容の編集に不便です。そこで、ちょっとした細工によって、filecontents 環境を `\end{document}` の後ろに書けるようにしてみましょう：

```latex
%#!pdflatex
\csname texadvent2026@twice\endcsname
\documentclass{article}
\makeatletter
  \begingroup
    \lccode`\<=`\{ \lccode`\>=`\}
  \lowercase{\endgroup
  \long\@namedef{texadvent2026@twice}#1\end<document>{
    \endgroup}
  \begingroup \@makeother\{ \@makeother\}
    \input{\jobname}}
\makeatother
\usepackage{graphicx}
\begin{document}
\begin{figure}[p]
  \includegraphics[width=\textwidth]{\jobname-2.eps}
  \caption{A snowman generated with GPT Image 2.5}
\end{figure}
\end{document}

\IfFileExists{\jobname-2.eps}{\endinput}{}
\begin{filecontents*}{\jobname-2.eps}
ここに EPS（abstract_snow_figure.eps）の中身を入れる。
\end{filecontents*}
```

ファイル全体は長いので[リポジトリ](https://github.com/tairahikaru/texadvent2026/tree/main/_includes/abstract_snow_figure.tex)で見てください。

![EPS 利用した雪だるま 2](abstract_snow_figure_output.jpg)

なお、EPS 画像を TeX が Ghostscript を呼び出さず直接扱える Purified EPS にしたり、PGF に変換したりする試みについては、鹿野さんの「[2018 年でも EPS ファイルを TeX で使う](https://golden-lucky.hatenablog.com/entry/2018/12/04/183000)」が参考になります。

# PDFにして持ち運ぼう

PDF の仕様によれば、`/ASCII85Decode` を利用することで、ストリーム中のデータを ASCII 形式に符号化しておくことができます。
すでに ASCII のみからなる EPS ファイルがあった場合、Ghostscript を利用しておおむね ASCII のみからなる PDF を作れます：

```sh
$ ps2pdf -dEPSCrop -dASCII85EncodePages=true -dCompatibilityLevel=1.4 input.eps output.pdf
```

こうしておけば、EPS と比べてファイルサイズも大幅に抑えられ、さらには dvipdfmx などでも扱いやすくなりますね。
というわけで結局雪だるまを貼るのに EPS を使う必要はないのでした。

PDF であれば、複数の画像ファイルを単一ファイルにすることもカンタンです：

```sh
$ magick input_a.jpg input_b.jpg binary.pdf
$ pdf2ps binary.pdf ascii.ps
$ ps2pdf -dASCII85EncodePages=true -dCompatibilityLevel=1.4 ascii.ps output.pdf
```

ただし、これらの方法によりできた PDF 雪だるまを LaTeX ファイルに閉じ込めるには、もう一手間必要になります。以下の操作はもしかしたら Ghostscript のバージョンなどに依存している可能性がありますが、私の手元で必要だった手順を述べることにします。

出力された PDF ファイルの最後の方に、次のような行があります：
```pdf
<?xpacket begin='﻿' id='W5M0MpCehiHzreSzNTczkc9d'?>
```

おそらく
```pdf
<?xpacket begin='' id='W5M0MpCehiHzreSzNTczkc9d'?>
```
のように見えていることと思いますが、`begin=''`の中に BOM `^^ef^^bb^^bf` が存在します。TeX ではこの BOM はうまく書き出されません。
一方、取り除いてしまうと、この後のオフセットが狂ってしまいます。なので、3 バイト取り除く代わりに空白を 3 つ入れることにしましょう。結局この行は次のようにします：
```pdf
<?xpacket begin=''    id='W5M0MpCehiHzreSzNTczkc9d'?>
```

オフセットを変える原因はまだあります。この行より後ろに、
```pdf
                                                                        
```
（空白が並んでいます）や、
```pdf
0000000000 65535 f 
```
（最後の文字が空白です）といった、空白で終わる行があります。TeX の仕様として、行読み込み時に末尾に連なる空白が無視されてしまうというものがあるので、これらはうまく書き出せません。これは、カテゴリコードの変更により解決できない問題です。

filecontents 環境を諦めるのも手ですが、ここではもう少し楽をした方法を取ることにします。
このように生成した PDF 中に文字 `|` は現れにくいと思われるので、この文字のカテゴリコードを 9 にして末尾に置くことで対処すればよいでしょう。一応 PDF ファイル中に `|` がないことを確認してください。

たとえば、先ほどの行は次のようにします：
```pdf
                                                                        |
```
```pdf
0000000000 65535 f |
```

こうして複数の雪だるまを閉じ込めた PDF ファイルを利用する例を示します：

```latex
%#!ptex2pdf -l -u
\csname texadvent2026@twice\endcsname
\documentclass[dvipdfmx,landscape]{jsarticle}
\usepackage{bxpapersize}
\makeatletter
  \begingroup
    \lccode`\<=`\{ \lccode`\>=`\}
  \lowercase{\endgroup
  \long\@namedef{texadvent2026@twice}#1\end<document>{
    \endgroup}
  \begingroup \@makeother\{ \@makeother\}
    \input{\jobname}}
\makeatother
\usepackage{graphicx}
\begin{document}
\begin{figure}[p]%
  \centering
  \hfill
  \begin{minipage}{0.43\textwidth}%
    \includegraphics[width=\textwidth, page=1]{\jobname-1.pdf}
  \end{minipage}\hfill
  \begin{minipage}{0.43\textwidth}%
    \includegraphics[width=\textwidth, page=2]{\jobname-1.pdf}
  \end{minipage}\hfill
  \caption{Snowwomen generated with GPT Image 2.5}
\end{figure}
\end{document}

\IfFileExists{\jobname-1.pdf}{\endinput}{}
\catcode`\|=9
\begin{filecontents*}{\jobname-1.pdf}
ここに PDF（snowwomen.pdf）の中身を入れる。
\end{filecontents*}
\catcode`\|=12
```

ファイル全体は長いので[リポジトリ](https://github.com/tairahikaru/texadvent2026/tree/main/_includes/snowwomen.tex)で見てください。

![PDF 利用した雪だるま](snowwomen_output.jpg)

# おわり

ずっと一緒だよ

# 権利情報

この記事の雪だるまのうち、「generated with GPT Image 2.5」の表記のあるものは AI により生成しています。
これらの画像のうち、`snowman_mount_fuji_woodblock*` に関しては、『[富嶽三十六景 凱風快晴](https://ja.wikipedia.org/wiki/%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB:Katsushika_Hokusai_-_Fine_Wind,_Clear_Morning_(Gaif%C5%AB_kaisei)_-_Google_Art_Project.jpg)』を入力して似せるように指示を出しています。これ以外については、既存の作品を参照させるような指示はしていません。
これらについて、私が保持している権利があれば放棄し、[CC 0](https://creativecommons.org/publicdomain/zero/1.0/) とします。記事で示したコードも同様とします。自己責任でご自由にお使いください。

この記事自体については [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) とします。

{% endraw %}

