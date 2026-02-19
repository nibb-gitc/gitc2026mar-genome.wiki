# 宿題

**必ず以下の宿題を行なった上でトレーニングコースにのぞんでください。**

## はじめに

通常、本講義は、入門編に相当する「生命科学者のためのインフォマティクス入門」の発展として開催されています。

本講義は、コマンドラインによるUNIXの基本操作ができることを前提として進めます。UNIXの操作に慣れていない方や不安がある方は、事前に以下の資料等で自習を行い、基本的なコマンド操作に習熟した上で講義に臨んでください。

* 予習用資料：[インフォマティクス入門講義資料（最新版）](https://github.com/nibb-unix/gitc202602-unix/wiki)


## RNA-seq全般に関する宿題

* RNA-seqの主な目的を、2つ挙げてください。

## UNIXに関する宿題

トレーニングコースでのほとんどの操作はUNIX環境のコマンドラインで行います。UNIXのコマンドライン操作に慣れ、基本的なコマンドは把握しておいて下さい。トレーニングコース準備編のUNIX入門を全て把握する事が理想ではありますが、短期間で完全にマスターする事は困難です。本コース受講に際しては、最低限以下の内容までは把握して臨んでください。

* [UNIX基本コマンド（コーステキスト）](https://github.com/nibb-unix/gitc202602-unix/blob/main/textbook/1_unix.pdf)
（Web上で開くよりもダウンロードを推奨）

1. UNIXの階層型ディレクトリの構造を理解する。（上記テキスト p.7-10上に該当）

2. 次のコマンドに習熟しておく。テキストの該当ページを参照。

ファイル操作系
```
ls, cd, mkdir, pwd, cp
```
テキストデータ処理系
```
less, cat, head, tail, wc, grep
```
コマンドマニュアルの参照
```
man
```

3. リダイレクト、パイプの使い方を習熟しておく（UNIX基本コマンドテキスト 実習21, 22）

## NGS基本フォーマット・基本ツールに関する宿題

1. 以下の問題資料中で空欄となっているデータフォーマット名を埋めて完成させよ
* [問題資料](https://github.com/nibb-gitc/gitc2025sep-rnaseq/blob/main/documents/homework_ngsE.pdf)

* 参考資料
    + [バイオインフォマティクスデータフォーマット（コーステキスト）](https://github.com/nibb-unix/gitc202602-unix/blob/main/textbook/4_format.pdf)
    + [バイオインフォマティクス基本ツール（コーステキスト）](https://github.com/nibb-unix/gitc202602-unix/blob/main/textbook/5.1_%E5%9F%BA%E6%9C%AC%E3%83%84%E3%83%BC%E3%83%AB.pdf)

2. RNA-seq解析ソフトウェア「bowtie2」と「samtools」はそれぞれ何の目的で使われるものか、上記のコーステキストと併せて下記の公式マニュアルも参照して理解しておくこと
* [bowtie2](https://bowtie-bio.sourceforge.net/bowtie2/manual.shtml)
* [samtools](https://www.htslib.org/doc/samtools.html)

## IGV に関する宿題

IGV (NGSデータ可視化ソフトウェア)実習は自身で用意しているパソコンを使って行います。

* 用意したパソコンにIGVをインストールし、起動を確認してください。詳細は、[[セットアップのページ|setup]] を参照のこと。

## Rに関する宿題

コースではRを使った解析を行います。Rの基本的な操作に慣れておいてください。

トレーニングコースNGS解析入門のR入門を参考にしてください。

* [R入門（コーステキスト）](https://github.com/nibb-unix/gitc202602-unix/blob/main/textbook/2_R.pdf)

習熟度の目安としては、plotによる散布図の作製まで（R入門 コーステキスト p.1-39上に該当）は最低限マスターしておくこと。


## 統計学に関する宿題

1. 多変量解析では「距離」あるいは「類似度」を指標にデータ間の違いを表現します。
- ユークリッド距離
- コサイン係数
- 相関係数
- レーベンシュテイン（Levenshtein）距離
- ジャカードインデックス（Jaccard Index）
について予習して、講義に臨んでください。
2. 主成分分析の「主成分」とは何か、特に元のトランスクリプトームデータとどのような関係にある統計量か考えて（調べて）ください。
3. コースでRを使ったハンズオンを行うので、Rのコーディングは慣れておいてください。具体的には効率よくコーディングするために、
    - タブを使った補完機能はスムーズに行えること
    - Rの関数はある程度は頭に入っている


    とスムーズです。
    * 参考となるコードは[前回のコースの演習問題](https://github.com/nibb-gitc/gitc2024jul-rnaseq/wiki/ex601)で予習できます。
    * 上記演習問題で使用するデータ([Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_small.txt](https://github.com/nibb-gitc/gitc2025sep-rnaseq/blob/main/textbook/Sato_A_thaliana-P_syringae_arvRpt2_6h_expRatio_small.txt))


## Gene Ontology に関する宿題

1. Gene Ontology (GO) において扱われる、遺伝子の機能に関わる３つの側面とは何か、調べなさい。"Signal transduction" は、その３つのうちどれになるかを考えなさい。
2. 発現変動した遺伝子セットの中に、どのような機能の遺伝子が多く含まれるかを調べる手法としてエンリッチメント解析がある。一組のトランプから10枚のカードを抜き出したとき、赤札（ハート、ダイヤ）が５枚、絵札（JQK）が4枚含まれていた。このとき、赤札と絵札のどちらがよりエンリッチ（濃縮）していると言えるか考えなさい。