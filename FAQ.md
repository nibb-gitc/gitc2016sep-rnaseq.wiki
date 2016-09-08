## IGV
#### BLAT検索が用意されているゲノムに対してしかできない
IGVに付いているBLATはUCSCのBLATサーバに問い合わせをしているので、UCSCにあるゲノムに対してしか検索できない。Web BLATサーバを自前で用意すれば (http://genome.ucsc.edu/goldenPath/help/blatSpec.html) 自前のゲノムに対して検索できる（View > Preferences > Advanced にBLATサーバの設定がある）。 https://github.com/igvteam/igv/issues/296 にあるように、ローカルBLAT（コマンド）を使う機能付与を検討してくれそうなので、アップグレードに期待しましょう

#### マップされたリード全体につけられた色の意味
色の意味は、右クリックで表示されれる Color alignments by を変えることによって変更できる。insert sizeやpair orientationが選ばれているときは、ペアのアライメントの整合性がとれていないリード対に対して色がつく。その説明は insert sizeについては
http://software.broadinstitute.org/software/igv/interpreting_insert_size に、
pair orientation については http://software.broadinstitute.org/software/igv/interpreting_pair_orientations にある。
ただし、insert sizeの色は、マニュアルでは原色に近い赤と青で示されているが、実際にはくすんだ色（茶色と濃い紺色）で表示されているようである。また、pair orientationが異常である場合、相手方のリードが近傍にマップされていないことが多いため、見かけ上片側しかマップされていないように見えるが、ポップアップで表示される情報の Mate is mapped 以下を見ると、相手方リードがマップされた位置と向きを確認できる。
