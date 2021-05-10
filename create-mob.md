- [1. 事前に済ませてね](#1-事前に済ませてね)
- [2. テンプレートを作成する](#2-テンプレートを作成する)
- [3. 神器の基本情報の設定](#3-神器の基本情報の設定)

## 1. 事前に済ませてね
* [TSBリポジトリのクローン, ブランチを切っている状態](How-to-use-Git)
* 推奨拡張機能の導入

## 2. テンプレートを作成する
まずは[MC Datapack Utility](https://marketplace.visualstudio.com/items?itemName=ChenCMD.mc-datapack-utility)を利用してMOBアセットのテンプレートを作成します。

`Datapack: Create Datapack template`を実行してね。デフォルトだと`Shift + Alt + D -> Shift + Alt + T`を押すと動作するよ。

すると下記の画像みたいなメニューが出てくるから`データパックにテンプレートを追加する`を選択してね。

![image](https://user-images.githubusercontent.com/46134240/100603659-c3c40f00-3348-11eb-9c6b-a190e83f1dc1.png)

出てきたダイアログでデータパックを選択できるから`Asset`フォルダを指定するよ。

次にテンプレートを生成する名前空間を選択できるから下記の命名規則に沿って名前を入力してね。

> #### 神器名の命名規則
> * `<四桁のID>.<MOB名(snake_case)>`で名前を記述してね
> * 神器名は基本的に英語に翻訳したものを使うよ (英語が出来ない場合は[Google翻訳](https://translate.google.co.jp/?hl=ja&tab=wT)や[みらい翻訳](https://miraitranslate.com/trial), [DeepL](https://www.deepl.com/ja/translator)とか使ってみてね)
> * 各単語を`_`区切ってね
> * 英語に翻訳できないような物はローマ字にしてね
>
>   ローマ字にしたときに表記ゆれがあるような物は[ヘボン式](https://www.ezairyu.mofa.go.jp/passport/hebon.html)に従ってね

MOB名を入力すると生成するテンプレートを選ぶメニューが出るから、MOBに合わせたトリガーにチェックを付けて`OK`を押してね。

//TODO
![image]()

そしたら、IDと元となるMOBのID(entity_type)を聞かれると思うから入力してね。

これでテンプレートが`Asset/data/asset/functions/mob/<MOB名>/~`に生成されてるはずだよ。

## 3. 神器の基本情報の設定
> 注: ここから先基本的にfunction名は下記のような省略した形で記載するよ
>
> `Asset/data/asset/functions/mob/<MOB名>/summon/1.trigger.mcfunction` -> `~/summon/1.trigger.mcf`

生成されたテンプレートの中に`~/summon/1.trigger.mcf`ってfunctionがあるはずだよ。多分画像みたいになってるはずなんだけど。

//TODO
![image]()

下記の説明を読みながら9~55行の`… set value ～`の部分を記載してね

|     設定名      | 必須  |     設定する型      | 説明                                                    | 例                                                                           |
| :-------------: | :---: | :-----------------: | :------------------------------------------------------ | :--------------------------------------------------------------------------- |
|       ID        |   o   |         int         | MOBのID<br>スプレッドシートのID欄の物をそのまま入れてね | `… value 1`                                                                  |
|      Type       |   o   |       string        | 元となるEntityのID                                      | `… value "creeper"`                                                          |
|  Interferable   |   o   |       boolean       | そのMOBに神器等で干渉できるか否か                       | `… value true`                                                               |
|      Name       |   x   | TextComponentString | MOBの名前                                               | `… value '{"text":"神器名","color":"red"}'`                                  |
|     Health      |   x   |        Item         | MOBの体力                                               | `… value 50.0`                                                               |
| Weapon.Mainhand |   x   |        Item         | MOBがメインハンドに持つアイテム                         | `… value {id:"minecraft:stick",tag:{Enchantments:[{id:"sharpness",lvl:5}]}}` |
| Weapon.Offhand  |   x   |        Item         | MOBがオフハンドに持つアイテム                           | `… value {id:"minecraft:shield"}`                                            |
|   Armor.Head    |   x   |        Item         | MOBが頭に装備するアイテム                               | `… value {id:"minecraft:glass"}`                                             |
|   Armor.Chest   |   x   |        Item         | MOBが胴に装備するアイテム                               | `… value {id:"minecraft:iron_chestplate"}`                                   |
|   Armor.Legs    |   x   |        Item         | MOBが脚に装備するアイテム                               | `… value {id:"minecraft:golden_leggings"}`                                   |
|   Armor.Feet    |   x   |       double        | MOBが足に装備するアイテム                               | `… value {id:"minecraft:golden_boots"}`                                      |
|  AttackDamage   |   x   |       double        | MOBの攻撃力                                             | `… value 5.0`                                                                |
|     Defense     |   x   |       double        | MOBの防御力                                             | `… value 12.0`                                                               |
| SpecialDefense  |   x   |       double        | MOBの防具強度力                                         | `… value 4.0`                                                                |
|      Speed      |   x   |       double        | MOBの移動速度                                           | `… value 2.3`                                                                |
|   FollowRange   |   x   |       double        | MOBの探知範囲                                           | `… value 25.0`                                                               |
| KnockBackResist |   x   |       double        | MOBのノックバック耐性                                   | `… value 0.5`                                                                |
| Resist.Physical |   x   |         int         | MOBの物理属性耐性                                       | `… value 10`                                                                 |
|  Resist.Magic   |   x   |         int         | MOBの魔法属性耐性                                       | `… value 5`                                                                  |
|   Resist.Fire   |   x   |         int         | MOBの火属性耐性                                         | `… value 1`                                                                  |
|  Resist.Water   |   x   |         int         | MOBの水属性耐性                                         | `… value 5`                                                                  |
| Resist.Thunder  |   x   |         int         | MOBの雷属性耐性                                         | `… value 15`                                                                 |
