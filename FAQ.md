## IGV
#### BLAT検索が用意されているゲノムに対してしかできない
IGVに付いているBLATはUCSCのBLATサーバに問い合わせをしているので、UCSCにあるゲノムに対してしか検索できない。Web BLATサーバを自前で用意すれば (http://genome.ucsc.edu/goldenPath/help/blatSpec.html) 自前のゲノムに対して検索できる（View > Preferences > Advanced にBLATサーバの設定がある）。 https://github.com/igvteam/igv/issues/296 にあるように、ローカルBLAT（コマンド）を使う機能付与を検討してくれそうなので、アップグレードに期待しましょう