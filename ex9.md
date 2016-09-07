尾納さんへ、このページは未完成です！まだ印刷しないで。

#ex9 

## de novo RNA-seq assembly using Trinity


Trinity でRNA-seq readsをde novo assembling.

(注：TrinityはLinux上でしか稼働しないので、本講習ではskipする。)

### Input readsの準備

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
