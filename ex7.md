# Read pre-processing

## ex7-1

cutadaptを用いてpaired-endシーケンスデータのアダプタートリミングをせよ。

paired endとしてのトリミングと、single readとしてのトリミングを試し、
両者のread数を比較してみよう。

### Data

データファイルは、~/data/KY 以下に保存してある。

Input reads

* 2D_rep1_R1.fasta
* 2D_rep1_R2.fasta

### Run cutadapt

single readの場合
```sh
$ cutadapt \
-a AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC \
-q 20 \
-O 5 \
--minimum-length 50 \
-o single_trim_2D_rep1_R1.fastq \
2D_rep1_R1.fastq
```

paired readの場合
```sh
$ cutadapt \
-a AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC  \
-A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATC \
-q 20 \
-O 5 \
--minimum-length 50 \
-o pair_trim_2D_rep1_R1.fastq \
-p pair_trim_2D_rep1_R2.fastq \
2D_rep1_R1.fastq \
2D_rep1_R2.fastq
```

### wcコマンドを使って行数を確認

~~~
$ wc 2D_rep1_R1.fastq
  400000   500000 20839499 2D_rep1_R1.fastq

$ wc single_trim_2D_rep1_R1.fastq
 315412   394265 16423520 single_trim_2D_rep1_R1.fastq

fastqファイルは1read4行なので
Single readでのcutadaptでは、
100,000readsが78,853readsになったことが分かる。

$ wc pair_trim_2D_rep1_R1.fastq
 314816   393520 16393070 pair_trim_2D_rep1_R1.fastq

$ wc pair_trim_2D_rep1_R2.fastq
 314816   393520 16393070 pair_trim_2D_rep1_R2.fastq

Paired readでのcutadaptでは、
100,000 readが78,704 readsになっているのが分かる。
~~~


## おまけ（参考）　ex7-2

シェルスクリプトで連続的にcutadaptにかけてみよう

例）
```bash
for k in {2D_rep1,2D_rep2,2D_rep3}
do
INPUT1=$k\_R1.fastq
INPUT2=$k\_R2.fastq

OUTPUT1=trim_$INPUT1
OUTPUT2=trim_$INPUT2

cutadapt \
-a AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC \
-A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGTAGATCTCGGTGGTCGCCGTATC \
-q 20 \
-O 5 \
--minimum-length 50 \
-o $OUTPUT1 \
-p $OUTPUT2 \
$INPUT1 \
$INPUT2

done
```

