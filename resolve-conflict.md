# このページについて
神器やMob作成時にコンフリクトの解消が適当に行われるのが散見されるので正しい解消法を解説していきます。

# Conflictって何？
ブランチ同士をマージしようとする時、同じファイルに食い違いがありどう足し合わせればいいかわからないときに起きるエラーです。

TSBで神器、mobを作る時はmcfunctionでConflictが起きることはほぼ無いですが、

functionタグのjsonファイルは全神器やMobで共通のものがあるためConflictする可能性があります。

#### Conflictする可能性があるファイルの例
* click.carrot_on_a_stick.json
* give.json
* register.json

# どうやってConflictを解消するの？
A: ファイルによる。

一般論ではファイルごとに対処方法は違うのでエラー起こさないようによしなにやってとなりますが、

TSBの神器やMobで使われるjsopnファイルでは以下の手順で解消できます。

1. vscodeのgitのUIを開く
1. Conflictが起こっている場合そのファイルが表示されているので開く
1. Conflictしてる部分に[Accept Both Changes]というのがあるはずなのでそれを押す。
1. jsonファイルの中身を確認して同じfunctionが2回書かれていた場合片方を消して1個だけ残す。
1. 変更したjsonファイルを保存し、ステージ、コミットする。