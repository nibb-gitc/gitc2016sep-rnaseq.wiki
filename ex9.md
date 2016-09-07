（ex9は冊子体に含まれない）

#ex9: de novo RNA-seq assembly using Trinity

Trinity でRNA-seq readsをde novo assembling. 実戦演習２ [[case2]] でも使っているシーケンスデータを使って演習する。L1_R1.fastq　と　D1_R1.fastq　のRNA-seq reads をde novo アセンブルする。データの中身の説明については実戦演習２ [[case2]] のwiki pageを参照の事。

TrinityはLinux上でのみ動作するので、本練習では、基生研のLinuxクラスターコンピュータシステムである、bias4にログインして練習する。

## Set up

### Software
本解析に必要なソフトウェアは以下の通り。すべてbias4にインストール済みで、さらにパスが通してある。
* Trinity (インストール場所： ~/tools/tools/trinityrnaseq-2.2.0)

### Data

実戦演習2のデータを使う。

* ~/data/EX/practice2/D1_R1.fastq
* ~/data/EX/practice2/L1_R1.fastq

### 準備

TrinityはLinux上でのみ動作するので、本練習では、基生研のLinuxクラスターコンピュータシステムである「bias4」にログインして練習する。

bias4サーバ上に、今回のトレーニングコース受講生用の臨時アカウントを作製した。

* user name: gitc
* password: （配布用紙を参照の事）

bias4サーバへ ssh ログインする。

```
ssh gitc@bias4.nibb.ac.jp
```

### Input readsの準備

L1_R1.fastq　と　D1_R1.fastq　をひとつのファイルにまとめる。

```
$cat *.fastq > left_all.fq
```

Run Trinity
(example)
```sh
# prepare input reads
$ cat *.R1.fastq > left_all.fq
$ cat *.R2.fastq > right_all.fq

# Run Trinity
$ Trinity --seqType fq --left left_all.fq --right right_all.fq 
          --CPU 8 --max_memory 20G
```
Result: ''Trinity.fasta''

### Quality assessment

Trinityソフトウェアに含まれる　`TrinityStats.pl` でassembly statisticsをチェック。

```
$TRINITY_HOME/util/TrinityStats.pl Trinity.fasta
```
