# NIBB GITC 2026 春 ゲノム解析入門 〜アセンブルからアノテーションまで〜

**基礎生物学研究所 ゲノムインフォマティクス・トレーニングコース 2026年3月**

* [公式HP @ NIBB](https://www.nibb.ac.jp/gitc/2025-4th/)

---

## 参加者の方へ

### 宿題
参加者の皆さんは以下の宿題を終わらせてトレーニングコースにのぞんで下さい。
* [[宿題|homework]]

### 日程
* [[日程|program]]

---

## 講義資料

カラー版PDF (正常に表示されない場合はダウンロードしてご覧ください)

2026/3/3 17:30追記: 資料の公開は3/4以降となる可能性があります。ご了承ください。

### プログラム

1. **導入**
    1. [概論](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/1-1_GITC2026Mar_overview_HO.pdf)
    2. いきなり実践〜納豆菌のゲノム解析: 配布資料はありません。[[ex101]]をご確認ください。
2. **アセンブル**
    1. [k-mer解析とゲノムサイズ推定](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/2-1_GITC2026Mar_kmer_HO.pdf)
    2. [ゲノムのアセンブル](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/2-2_GITC2026Mar_assembly_HO.pdf)
    3. [遺伝子予測](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/2-3_GITC2026Mar_annot_gene_pred_HO.pdf)
3. **アノテーション**
    1. [機能アノテーション + オーソログ解析](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/3-1_homology.pdf)
    2. [Gene Ontology](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/3-2_GO.pdf)
        * gitc/data/IU/3_go に以下のファイルを置いてください。
            * [goslim_generic.obo](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/goslim_generic.obo)
            * [lth.emapper.annotations](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/lth.emapper.annotations)

4. **ゲノム情報の可視化**
    1. [ゲノムブラウザ概論](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/4-1_GITC2026Mar_Visualize_HO.pdf)
    2. [IGVとデータフォーマット](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/4-2_IGVとデータフォーマット.pdf)
5. **比較ゲノム解析**
    1. [比較ゲノム](https://github.com/nibb-gitc/gitc2026mar-genome/blob/main/textbook/5-1_GITC2026Mar_CompGenom_HO.pdf)

**実践演習**
* [[Exercise|Exercise]]


### 注意事項 (著作権・免責事項)

> **講義資料、サンプルデータおよびZoomでの講義動画について**
>
> * 使用する講義資料、サンプルデータおよび講義動画の著作権は基礎生物学研究所に帰属します。引用等のお問い合わせは重信教授まで (shige＠nibb.ac.jp)
>   * The copyright of the lecture materials belongs to the National Institute for Basic Biology, Japan. Unauthorized reproduction or commercial use is prohibited. For inquiries such as quotations, please contact Professor Shigenobu (shige＠nibb.ac.jp).
> * 使用する講義資料、サンプルデータおよび講義動画は個人的な使用範囲内でお使いいただけますが、営利目的での使用、複製、加工、転載、販売、再配布は一切禁止致します。
>   * Lecture materials, sample data and lecture videos to be used can be used within the scope of personal use, but use, duplication, processing, reprinting, sale, and redistribution for commercial purposes are strictly prohibited.
> * ダウンロードした講義資料、サンプルデータおよび講義動画に関連して参加者に直接的または間接的に発生する一切の損害（ハードウェア、ソフトウェアの破損、不具合等を含む。また、通常損害、特別損害、結果損害を問わない）および第三者からなされる請求について、基礎生物学研究所はその責任を一切負いません。
>   * NIBB does not take any responsibility for any direct or indirect damages (including hardware, software damage, defects, etc.) related to downloaded lecture materials, sample data and lecture videos, regardless of damages and claims made by third parties.

---

## サポート情報

### アンケート
トレーニングコース終了後、アンケートにご協力ください。
* [受講生](https://forms.gle/ye1eeiAvmvBGER5U7)

### サンプルデータ
トレーニングコースで使用したデータはこちらです。非常に重いため(10GB)ダウンロード時にご注意ください。
* [サンプルデータ](https://www.nibb.ac.jp/gitc/dataset/gitc202603.html)

### よくある質問 (FAQ)
* [[FAQ|FAQ]]

### Errata (正誤表)
* [[Errata|Errata]]
テキストの修正個所が見つかればここに記します。練習問題はWikiを直接修正します。

### その他
* [[Tips]]

---

## 参考情報

### インフォマティクス入門
* [NIBB GITC 2026年02月 インフォマティクス入門](https://github.com/nibb-unix/gitc202602-unix/wiki)

### Web links

**計算科学研究センター**
* [RCCSホームページ](https://ccportal.ims.ac.jp/)

**NGS Informatics**
* [samtools](http://www.htslib.org)
* [bowtie2](http://bowtie-bio.sourceforge.net/bowtie2/index.shtml)
* [RSEM](http://deweylab.biostat.wisc.edu/rsem/)
* [bedtools](https://github.com/arq5x/bedtools2)
* [IGV](http://www.broadinstitute.org/software/igv/)
* [JBrowse](http://jbrowse.org/)
* [HISAT2](https://ccb.jhu.edu/software/hisat2/index.shtml)
* [StringTie](http://www.ccb.jhu.edu/software/stringtie/)
* [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
* [Salmon](https://combine-lab.github.io/salmon/)
* [SRAtoolkit](https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=toolkit_doc&f=std)
* [cutadapt](https://cutadapt.readthedocs.io/en/stable/)
* [seqkit](https://bioinf.shenwei.me/seqkit/)

**R**
* [R home](https://www.r-project.org/)
* [Bioconductor](http://www.bioconductor.org/)
    * [edgeR](http://www.bioconductor.org/packages/release/bioc/html/edgeR.html)

**Programming**
* [BioRuby](http://bioruby.open-bio.org/)
* [BioPerl](http://bioperl.org)
* [BioPython](http://biopython.org/wiki/Main_Page)

**Gene Ontology**
* [Gene Ontology Consortium](http://www.geneontology.org/)

**NGS Informatics (Obsolete)**
* [eXpress](http://bio.math.berkeley.edu/eXpress/overview.html)
* [tophat2](https://ccb.jhu.edu/software/tophat/index.shtml)
* [cufflinks](http://cole-trapnell-lab.github.io/cufflinks/)

### 参考図書
自習の参考に。

* **新Linux/UNIX入門 改訂**（ソフトバンククリエイティブ）
    * 林晴比古 [ISBN: 9784797327427]
* **バイオサイエンスの統計学―正しく活用するための実践理論** (南江堂)
    * 市原清志 [ISBN: 978-4-524-22036-6]
* **Rの基礎とプログラミング技法** (丸善出版)
    * U.リゲス著 石田基広訳 [ISBN: 978-4-621-06131-2]