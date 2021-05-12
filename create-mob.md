- [1. 事前に済ませてね](#1-事前に済ませてね)
- [2. テンプレートを作成する](#2-テンプレートを作成する)
- [3. MOBのステータスの設定](#3-mobのステータスの設定)
- [4. MOBの処理を記載する](#4-mobの処理を記載する)
  - [4.1. 各トリガーに関する詳細な情報](#41-各トリガーに関する詳細な情報)
    - [Tick (~/tick/*.mcf)](#tick-tickmcf)
      - [asset:contextに含まれる情報](#assetcontextに含まれる情報)
    - [Attack (~/attack/*.mcf)](#attack-attackmcf)
      - [asset:contextに含まれる情報](#assetcontextに含まれる情報-1)
    - [Hurt (~/hurt/*.mcf)](#hurt-hurtmcf)
      - [asset:contextに含まれる情報](#assetcontextに含まれる情報-2)
    - [Death (~/death/*.mcf)](#death-deathmcf)
      - [asset:contextに含まれる情報](#assetcontextに含まれる情報-3)
- [5. 基本的な情報](#5-基本的な情報)
  - [テスト方法](#テスト方法)
  - [対象に～する](#対象にする)
  - [いろいろ作りたくない！ coreになんかないの？](#いろいろ作りたくない-coreになんかないの)
- [6. Q & A](#6-q--a)
  - [Q. MOBがうまく動かないんだけど:anger:](#q-mobがうまく動かないんだけどanger)
  - [Q. GitEmojiの使い方わからない><](#q-gitemojiの使い方わからない)
  - [Q. 情報が足りないんだけど:anger:](#q-情報が足りないんだけどanger)

## 1. 事前に済ませてね
* [TSBリポジトリのクローン, ブランチを切っている状態](How-to-use-Git)
* 推奨拡張機能の導入


## 2. テンプレートを作成する
まずは[MC Datapack Utility](https://marketplace.visualstudio.com/items?itemName=ChenCMD.mc-datapack-utility)を利用してMOBアセットのテンプレートを作成するよ。
`Datapack: Create Datapack template`を実行してね。デフォルトだと`Shift + Alt + D -> Shift + Alt + T`を押すと動作するよ。
すると下記の画像みたいなメニューが出てくるから`データパックにテンプレートを追加する`を選択してね。
![image](https://user-images.githubusercontent.com/46134240/100603659-c3c40f00-3348-11eb-9c6b-a190e83f1dc1.png)
出てきたダイアログでデータパックを選択できるから`Asset`フォルダを指定するよ。
次にテンプレートを生成する名前空間を選択できるから下記の命名規則に沿って名前を入力してね。

> #### MOB名の命名規則
> * `<四桁のID>.<MOB名(snake_case)>`で名前を記述してね
> * MOB名は基本的に英語に翻訳したものを使うよ (英語が出来ない場合は[Google翻訳](https://translate.google.co.jp/?hl=ja&tab=wT)や[みらい翻訳](https://miraitranslate.com/trial), [DeepL](https://www.deepl.com/ja/translator)とか使ってみてね)
> * 各単語を`_`区切ってね
> * 英語に翻訳できないような物はローマ字にしてね
>
>   ローマ字にしたときに表記ゆれがあるような物は[ヘボン式](https://www.ezairyu.mofa.go.jp/passport/hebon.html)に従ってね

MOB名を入力すると生成するテンプレートを選ぶメニューが出るから、MOBに合わせたトリガーにチェックを付けて`OK`を押してね。

//TODO
![image]()

そしたら、IDと元となるMOBのID(entity_type)を聞かれると思うから入力してね。
これでテンプレートが`Asset/data/asset/functions/mob/<MOB名>/~`に生成されてるはずだよ。


## 3. MOBのステータスの設定
> 注: ここから先基本的にfunction名は下記のような省略した形で記載するよ
> `Asset/data/asset/functions/mob/<MOB名>/summon/1.trigger.mcfunction` -> `~/summon/1.trigger.mcf`

生成されたテンプレートの中に`~/summon/1.trigger.mcf`ってfunctionがあるはずだよ。多分画像みたいになってるはずなんだけど。
下記の説明を読みながら9~55行の`… set value ～`の部分を記載してね

//TODO
![image]()

|     設定名      | 必須  |     設定する型      | 説明                                                                                        | 例                                                                           |
| :-------------: | :---: | :-----------------: | :------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------- |
|       ID        |   o   |         int         | MOBのID<br>スプレッドシートのID欄の物をそのまま入れてね                                     | `… value 1`                                                                  |
|      Type       |   o   |       string        | 元となるEntityのID                                                                          | `… value "creeper"`                                                          |
|  Interferable   |   o   |       boolean       | そのMOBに神器等で干渉できるか否か                                                           | `… value true`                                                               |
|      Name       |   x   | TextComponentString | MOBの名前                                                                                   | `… value '{"text":"MOB名","color":"red"}'`                                  |
|     Health      |   x   |        Item         | MOBの体力                                                                                   | `… value 50.0`                                                               |
| Weapon.Mainhand |   x   |        Item         | MOBがメインハンドに持つアイテム                                                             | `… value {id:"minecraft:stick",tag:{Enchantments:[{id:"sharpness",lvl:5}]}}` |
| Weapon.Offhand  |   x   |        Item         | MOBがオフハンドに持つアイテム                                                               | `… value {id:"minecraft:shield"}`                                            |
|   Armor.Head    |   x   |        Item         | MOBが頭に装備するアイテム                                                                   | `… value {id:"minecraft:glass"}`                                             |
|   Armor.Chest   |   x   |        Item         | MOBが胴に装備するアイテム                                                                   | `… value {id:"minecraft:iron_chestplate"}`                                   |
|   Armor.Legs    |   x   |        Item         | MOBが脚に装備するアイテム                                                                   | `… value {id:"minecraft:golden_leggings"}`                                   |
|   Armor.Feet    |   x   |       double        | MOBが足に装備するアイテム                                                                   | `… value {id:"minecraft:golden_boots"}`                                      |
|  AttackDamage   |   x   |       double        | MOBの攻撃力                                                                                 | `… value 5.0`                                                                |
|     Defense     |   x   |       double        | MOBの防御力<br>大ダメージの場合0.8%/1pt、小ダメージの場合約4%/1ptカット<br>20ptを上限とする | `… value 12.0`                                                               |
| SpecialDefense  |   x   |       double        | MOBの防具強度力<br>1ptにつきダメージを大きく減らす<br>30ptを上限とする                      | `… value 4.0`                                                                |
|      Speed      |   x   |       double        | MOBの移動速度                                                                               | `… value 2.3`                                                                |
|   FollowRange   |   x   |       double        | MOBの探知範囲                                                                               | `… value 25.0`                                                               |
| KnockBackResist |   x   |       double        | MOBのノックバック耐性                                                                       | `… value 0.5`                                                                |
| Resist.Physical |   x   |         int         | MOBの物理属性耐性                                                                           | `… value 10`                                                                 |
|  Resist.Magic   |   x   |         int         | MOBの魔法属性耐性                                                                           | `… value 5`                                                                  |
|   Resist.Fire   |   x   |         int         | MOBの火属性耐性                                                                             | `… value 1`                                                                  |
|  Resist.Water   |   x   |         int         | MOBの水属性耐性                                                                             | `… value 5`                                                                  |
| Resist.Thunder  |   x   |         int         | MOBの雷属性耐性                                                                             | `… value 15`                                                                 |


## 4. MOBの処理を記載する
MOBのステータスを記載したら、最後にそのMOBがそのトリガー時にする処理を記載するよ。
具体的には、各トリガーの`~/<トリガー名>/2.<トリガー名>.mcfに処理を記載してね。

### 4.1. 各トリガーに関する詳細な情報

#### Tick (~/tick/*.mcf)

##### asset:contextに含まれる情報
```
root
├ id : int
└ Health : float
```

#### Attack (~/attack/*.mcf)

攻撃先のプレイヤーにタグ: `Victim`が付与されているよ。

##### asset:contextに含まれる情報
```
root
├ id : int
└ Health : float
```

#### Hurt (~/hurt/*.mcf)

ダメージの要因となったプレイヤーにタグ: `Attacker`が付与されているよ。
このトリガーは`lib:damage/`を利用した攻撃、もしくはバニラの攻撃手段でしかトリガーされないよ

##### asset:contextに含まれる情報
```
root
├ id : int
└ Health : float
```

#### Death (~/death/*.mcf)

死ぬ原因となったプレイヤーがいた場合、そのプレイヤーにタグ: `Killer`が付与されているよ。
また、このトリガーでは実行元が判別用のアイテムになっているので使用できないよ。
MOB等についてるスコアとかも参照できないので気をつけてね。

##### asset:contextに含まれる情報
```
root
└ id : int
```

## 5. 基本的な情報
* [コーディング規則](convetion)にしたがってね

* 一時的にスコアを扱いたいときはobjective: `Temporary`を使ってね。

  ※最後にresetを必ずしてね

* 一時的にstorageを扱いたいときはstorage: `asset:temp`を使ってね。

  ※これも最後にremoveを必ずしてね

* tickを跨ぐスコアを使いたい場合はテンプレート生成時に`MOB/テンプレート: 初期化処理`を選択してスコアボードを追加してね

* MOBでobject, tag, score_holderを定義する際はほかのMOBと干渉しないように、名前の先頭に`IDを36進数に変換した値.`をつけてね
IDが123の場合：123の36進数 = 3fなので、`3f.Target`や`3f.Time`などの命名にする
36進数への変換は[ここ](https://www.muryou-tools.com/sinsuu-change.php)でできるよ

* 何らかの要因でforceloadチャンクを利用したい場合、10000 2 10000 ~ 10016 255 10016の範囲を使ってね。
  10000 0(1) 10000にはシャルカーボックスがあるので注意。

* -1 -1 ~ 0 0は常にロードされてるけど描画に影響する物には使わないでね

* entity: 0-0-0-0-0はkillしたりしない限り自由に利用することができるよ(e.g. Pos代入, Pos取得)
  ただし、利用前の状況は想定できないので必ず上書き類の動作をしてね

### テスト方法
ワールドに入って`function asset:mob/<MOB名>/summon/2.summon`を実行してね。

### 対象に～する
[API](api)のページを参照してね。

### いろいろ作りたくない！ coreになんかないの？
[Libraries](libraries)のページを参照してみてね。無かったらちぇんにメンション飛ばしてくれたら実装するかも。

## 6. Q & A
### Q. MOBがうまく動かないんだけど:anger:
A. いろいろな理由があるけど、とりあえずgame outputを確認してみて

game outputはランチャーの設定から`ゲーム開始時に出力ログを開く(en: Open output log when games start)`にチェックをつけることで確認できるよ。

エラーが出てたらそれの通りに従ってみてね。エラーが出てなかったり、エラーの意味が分からないときはちぇんにメンション飛ばして聞いてみてね。

### Q. GitEmojiの使い方わからない><
A. PullRequestをmasterにmergeするときにこっちでつけるから使わなくても大丈夫。

### Q. 情報が足りないんだけど:anger:
A. いや本当にごめんなさい。足りない部分教えてくれたら優先して記述します。