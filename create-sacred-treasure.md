- [1. 事前に済ませてね](#1-事前に済ませてね)
- [2. テンプレートを作成する](#2-テンプレートを作成する)
- [3. 神器の基本情報の設定](#3-神器の基本情報の設定)
    - [SlotIDについて](#slotidについて)
    - [slot: autoについて](#slot-autoについて)
    - [トリガーのリスト](#トリガーのリスト)
    - [信仰のリスト](#信仰のリスト)
    - [消費アイテムに関する説明の形式](#消費アイテムに関する説明の形式)
    - [攻撃情報の書式](#攻撃情報の書式)
    - [CoolDownの種類](#cooldownの種類)
    - [AttributeModifiersのUUIDの形式](#attributemodifiersのuuidの形式)
- [4. 神器の処理の記述](#4-神器の処理の記述)
  - [4.1. トリガーのイベントを受け取る](#41-トリガーのイベントを受け取る)
  - [4.2. 発動条件をチェックする](#42-発動条件をチェックする)
  - [4.3. 神器の効果を作る](#43-神器の効果を作る)
- [5. 基本的な情報](#5-基本的な情報)
  - [tickをまたぐ処理の実装の仕方](#tickをまたぐ処理の実装の仕方)
  - [storage: `asset:context`に入っている情報](#storage-assetcontextに入っている情報)
  - [テスト方法](#テスト方法)
  - [対象に～する](#対象にする)
  - [いろいろ作りたくない！ coreになんかないの？](#いろいろ作りたくない-coreになんかないの)
- [6. Q & A](#6-q--a)
  - [Q. 神器が動かないんだけど:anger:](#q-神器が動かないんだけどanger)
  - [Q. GitEmojiの使い方わからない><](#q-gitemojiの使い方わからない)
  - [Q. この音だけPlaysoundで鳴らないんだけど？](#q-この音だけplaysoundで鳴らないんだけど)
  - [Q. 情報が足りないんだけど:anger:](#q-情報が足りないんだけどanger)

## 1. 事前に済ませてね
* [TSBリポジトリのクローン, ブランチを切っている状態](How-to-use-Git)
* 推奨拡張機能の導入

## 2. テンプレートを作成する
まずは[MCDatapackUtility](https://marketplace.visualstudio.com/items?itemName=ChenCMD.mc-datapack-utility)を利用して神器アセットのテンプレートを作成するよ。  
`Datapack: Create Datapack template`を実行してね。デフォルトだと`Shift + Alt + D -> Shift + Alt + T`を押すと動作するよ。  
すると下記の画像みたいなメニューが出てくるから`データパックにテンプレートを追加する`を選択してね。

![image](https://user-images.githubusercontent.com/46134240/100603659-c3c40f00-3348-11eb-9c6b-a190e83f1dc1.png)

出てきたダイアログでデータパックを選択できるから`Asset`フォルダを指定するよ。

次にテンプレートを生成する名前空間を選択できるから下記の命名規則に沿って名前を入力してね。

> #### 神器名の命名規則
> * `<四桁のID>.<神器名(snake_case)>`で名前を記述してね
> * 神器名は基本的に英語に翻訳したものを使うよ (英語が出来ない場合は[Google翻訳](https://translate.google.co.jp/?hl=ja&tab=wT)や[みらい翻訳](https://miraitranslate.com/trial), [DeepL](https://www.deepl.com/ja/translator)とか使ってみてね)
> * 各単語を`_`区切ってね
> * 英語に翻訳できないような物はローマ字にしてね
>
>   ローマ字にしたときに表記ゆれがあるような物は[ヘボン式](https://www.ezairyu.mofa.go.jp/passport/hebon.html)に従ってね

神器名を入力すると生成するテンプレートを選ぶメニューが出るから、神器に合わせたトリガーにチェックを付けて`OK`を押してね。

![image](https://user-images.githubusercontent.com/46134240/100609016-abf08900-3350-11eb-824e-6d15a3d20237.png)

これでテンプレートが`Asset/data/asset/functions/sacred_treasure/<神器名>/~`に生成されてるはずだよ。

note: slotがhotbarの神器を作る場合は「神器/テンプレート」は選択せず「神器/テンプレート(hotbar)」を選択してね。

## 3. 神器の基本情報の設定
> 注: ここから先基本的にfunction名は下記のような省略した形で記載するよ
>
> `Asset/data/asset/functions/sacred_treasure/<神器名>/give/2.give.mcfunction` -> `~/give/2.give.mcf`

生成されたテンプレートの中に`~/give/2.give.mcf`ってfunctionがあるはずだよ。多分画像みたいになってるはずなんだけど。

![image](https://user-images.githubusercontent.com/46134240/104893390-b7f2e180-59b6-11eb-858f-a6d1b6de87ef.png)

下記の説明を読みながら11~40行の`… set value ～`の部分を記載してね

|         設定名         | 必須  |       設定する型       | 説明                                                                                       | 例                                                                                 |
| :--------------------: | :---: | :--------------------: | :----------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------- |
|           ID           |   o   |        Integer         | 神器のID<br>スプレッドシートのID欄の物をそのまま入れてね                                   | `… value 1`                                                                        |
|          Item          |   o   |         ItemID         | 元となるアイテムのID                                                                       | `… value "minecraft:glass"`                                                        |
|          Name          |   o   |     TextComponent      | 神器の名前<br>defaultでitalicは設定されるよ                                                | `… value '{"text":"神器名","color":"green"}'`                                      |
|          Lore          |   o   |    TextComponent[]     | 神器の説明文<br>defaultでitalicとcolorは設定されるよ                                       | `… value ['{"text":"1行目"}','{"text":"2行目"}']`                                  |
|        CostText        |   ×   |     TextComponent      | 消費アイテムに関する説明<br>表記については下記参照                                         | `… value '[{"translate":"item.minecraft.gunpower"},{"text":" x3"}]'`               |
|     RemainingCount     |   ×   |        Integer         | 使用回数<br>ここに書いた回数がそのまま使える回数だよ                                       | `… value 5`                                                                        |
|          Slot          |   o   |    String(下記参照)    | 発動する際のスロット<br>記述はSlotIDについて参照                                           | `… value "auto"`                                                                   |
|        Trigger         |   o   |    String(下記参照)    | 発動するトリガー<br>記述はトリガーのリスト参照                                             | `… value "onClick"`                                                                |
|       Condition        |   ×   |     TextComponent      | 発動する条件                                                                               | `… value '{"text":"スニーク"}'`                                                    |
|       AttackInfo       |   ×   |       Component        | 攻撃に関する情報                                                                           | `… value {Damage:[0,1],AttackType:[Physical],ElementType:[Water],BypassResist:1b}` |
|         MPCost         |   o   |        Integer         | MP消費量                                                                                   | `… value 10`                                                                       |
|       MPRequire        |   ×   |        Integer         | MP必要量<br>設定しなかった場合消費量と同じになるよ                                         | `… value 50`                                                                       |
|     LocalCooldown      |   ×   |        Integer         | 神器のクールダウン<br>tickで指定してね                                                     | `… value 80`                                                                       |
|    SpecialCooldown     |   ×   |        Integer         | 特殊クールダウン<br>これが設定されいる神器は共通のクールダウンを持つよ<br>tickで指定してね | `… value 20`                                                                       |
| DisableCooldownMessage |   ×   |        Boolean         | 神器のクールダウンが未終了状態で使用時<br>出てくるメッセージを無効化するか否か             | `… value true`                                                                     |
|       CanUsedGod       |   o   | String\[\]\(下記参照\) | 使用することのできる信仰<br>記述は信仰のリスト参照                                         | `… value ["Flora","Nyaptov","Wi-ki"]`                                              |
|       CustomNBT        |   ×   |      NBTCompound       | 追加でアイテムに指定したいNBT<br>エンチャント等に使うよ                                    | `… value {tag:{Enchantments:[{id:"sharpness",lvl:1s}]}}`                           |

#### SlotIDについて
他の場所でも使われるけどIDはこの9つのみだよ
|    ID     | 対応する場所 | 実装済 |
| :-------: | :----------: | :----: |
| mainhand  | メインハンド |   o    |
|  offhand  |  オフハンド  |   o    |
|   feet    |    足防具    |   o    |
|   legs    |    脚防具    |   o    |
|   chest   |    胸防具    |   o    |
|   head    |    頭防具    |   o    |
| inventory | インベントリ |   x    |
|  hotbar   |  ホットバー  |   o    |
|   auto    |   自動判定   |   o    |

#### slot: autoについて
autoは以下のトリガーが指定されてるとき、神器のスロットを自動で判別してくれるよ  
その他のトリガーを指定した時はエラーを出力するから気を付けてね。

* 人参棒クリック
* 飲食

#### トリガーのリスト
|           ID           | トリガー                 | 実装済 |      ID      | トリガー                                                           | 実装済 |
| :--------------------: | :----------------------- | :----: | :----------: | :----------------------------------------------------------------- | :----: |
|        onClick         | 右クリック               |   o    |    sneak     | スニーク                                                           |   o    |
|          shot          | 発射                     |   ×    |   sneak1s    | 1秒間スニーク                                                      |   o    |
|        itemUse         | 使用                     |   o    |   sneak2s    | 2秒間スニーク                                                      |   o    |
|        onAttack        | Entityを攻撃             |   o    |   sneak3s    | 3秒間スニーク                                                      |   o    |
|    onAttackByMelee     | Entityを近接攻撃         |   o    |   sneak4s    | 4秒間スニーク                                                      |   o    |
|  onAttackByProjectile  | Entityを遠距離攻撃       |   o    |   sneak5s    | 5秒間スニーク                                                      |   o    |
|        onDamage        | 被ダメージ               |   o    |   sneak10s   | 10秒間スニーク                                                     |   o    |
|  onDamageFromExplode   | 被爆発ダメージ           |   o    |  keepSneak   | 0秒以上スニーク                                                    |   o    |
|    onDamageFromBurn    | 被延焼ダメージ           |   o    | keepSneak1s  | 1秒間以上スニーク                                                  |   o    |
|   onDamageFromEntity   | 被攻撃ダメージ           |   o    | keepSneak2s  | 2秒間以上スニーク                                                  |   o    |
|   onDamageFromMelee    | 被近接ダメージ           |   o    | keepSneak3s  | 3秒間以上スニーク                                                  |   o    |
| onDamageFromProjectile | 被遠距離ダメージ         |   o    | keepSneak4s  | 4秒間以上スニーク                                                  |   o    |
|        onKilled        | Entityを殺害             |   o    | keepSneak5s  | 5秒間以上スニーク                                                  |   o    |
|    onKilledByMelee     | Entityを近接攻撃で殺害   |   o    | keepSneak10s | 10秒間以上スニーク                                                 |   o    |
|  onKilledByProjectile  | Entityを遠距離攻撃で殺害 |   o    |   passive    | 常時                                                               |   o    |
|       equipping        | 装備の着脱時             |   o    |    rejoin    | プレイヤーの再join時<br>必ず[ここ](RejoinRule)を読んで使用すること |   o    |


#### 信仰のリスト
|   ID    | 神         |
| :-----: | :--------- |
|  Flora  | フローラ   |
|  Urban  | ウルバン   |
| Nyaptov | ニャプトフ |
|  Wi-ki  | ウィ=キ    |
|  Rumor  | ルーモア   |

`… value "ALL"`と書くことで`… value ["Flora","Urban","Nyaptov","Wi-ki","Rumor"]`を省略可能

#### 消費アイテムに関する説明の形式
`アイテム x個数`の形式で書いてね  
要求するアイテムがバニラアイテムの場合、translateを使って記載してね

アイテム: `{"translate":"item.minecraft.<itemID>"}`

ブロック: `{"translate":"block.minecraft.<itemID>"}`

例: `'[{"translate":"item.minecraft.gunpower"},{"text":" x3"}]'`

#### 攻撃情報の書式
AttackInfoに以下の要素を任意で設定してね。  
以下のうち1つでも設定されていたら残りは初期値が設定されるよ。

|     設定      |             型             | 説明                                                                                                                                                  | 未設定時の値               |
| :-----------: | :------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------- |
|    Damage     | Literal/[Literal, Literal] | ダメージ量<br>そのまま値(文字列も可)を入れるか<br>`[<最小>, <最大>]`のListにしてね<br>Listを使う場合はList内の型をそろえてね                          | `"???"`                    |
|  AttackType   |          String[]          | AttackType<br>`[Physical,Magic]`のListにしてね                                                                                                        | `[Physical]`               |
|  ElementType  |          String[]          | ElementType<br>`[Fire,Water,Thunder,None]`のListにしてね                                                                                              | `[None]`                   |
| BypassResist  |          Boolean           | 防御を貫通するか否か                                                                                                                                  | `0b`                       |
| IsRangeAttack |           String           | 範囲攻撃/単体攻撃の種類<br>'never','probability','condition','every'<br>のいずれかを設定してね、それぞれ<br>単体,確率範囲,条件範囲,常時範囲をしめすよ | `secret`(範囲-不明 と表示) |
|  AttackRange  |          Literal           | 攻撃範囲<br> お好みの値を入れてね                                                                                                                     | `不明`                     |

例:
* 固定100ダメージの火属性魔法非貫通ダメージ：<br>`'{Damage:100.0,AttackType:[Magic],ElementType:[Fire],BypassResist:0b}'`
* 範囲12.31~31.27の火・水属性魔法貫通ダメージ：<br>`'{Damage:[12.31,31.27],AttackType:[Magic],ElementType:[Fire,Water],BypassResist:1b}'`
* 範囲5 ~ ∞の火・雷属性魔法貫通ダメージ：<br>`'{Damage:["5","∞"],AttackType:[Physical],ElementType:[Fire,Thunder],BypassResist:1b}'`

#### CoolDownの種類
神器の発動間隔を制御できるクールダウンにはLocalCoolDownとSpecialCoolDownがあるよ。  
* LocalCoolDown  
  そのアイテムにのみCoolDownがかかるよ。
* SpecialCoolDown  
  そのワールド全体でSpecialCoolDownを持つ神器全てにCoolDownがかかるよ。

#### AttributeModifiersのUUIDの形式
`UUID:[I;1,1,神器ID,Attributeの対応SlotNo]`の形式で書いてね

|   Slot   | SlotNo |
| :------: | :----- |
| mainhand | 1      |
| offhand  | 2      |
|   feet   | 3      |
|   legs   | 4      |
|  chest   | 5      |
|   head   | 6      |
|   hotbar   | 7      |

例: `'{…,UUID:[I;1,1,164,2],Slot:"offhand"}'`

Slot指定なし(Any)は干渉するから**使わないでね**

複数のスロットに効果を適用したい場合は、**個別にスロット指定してね**

## 4. 神器の処理の記述
### 4.1. トリガーのイベントを受け取る
テンプレートでトリガーを指定したと思うんだけど実はそれだけじゃまだ動かないんだよね。

このfunctionはそのトリガーを発動する神器がなんであれ実行されるから、そこから自分の神器の処理だけを次の処理に渡すよ。

だからトリガーイベントを受け取って処理する部分を作るよ。

テンプレートの中に`~/trigger/1.trigger.mcf`ってfunctionがあるはずだよ。多分画像みたいになってるはずなんだけど。

![image](https://user-images.githubusercontent.com/46134240/104895951-dad2c500-59b9-11eb-836c-1b49fe13fe9a.png)

このファイルが呼び出された時にstorage: `asset:context`の`id`にプレイヤーの各装備のIDが入ってるからそれをチェックして、`~/trigger/2.check_condition.mcf`を実行してね。

そのためにこのファイルの8行目、`id{<slot>:<id>}`を以下の形式で書き換えてね。

slot: slotIDを記入してね

id: `~/give/2.give.mcf`の12行目で定義した神器ID

### 4.2. 発動条件をチェックする
テンプレートの中に`~/trigger/2.check_condition.mcf`ってfunctionがあるはずだよ。多分画像みたいになってるはずなんだけど。

![image](https://user-images.githubusercontent.com/46134240/102341504-469cc900-3fdb-11eb-9d8f-b24b84f06f6c.png)

このfunctionでMPを持ってるかとかアイテムを持ってるかとかそもそも信仰があってるかとかを検査するよ。

8行目の最後にslotIDを記入してね

ここのファイルはアイテムを要求したりとか、特定の条件がないならslot以外記入する必要がないよ。

書く場合は10行目からの部分に書いてね。発動条件が満たされてない場合はCanUsedタグをremoveするように処理するといいよ。

### 4.3. 神器の効果を作る
テンプレートの中に`~/trigger/3.main.mcf`ってfunctionがあるはずだよ。多分画像みたいになってるはずなんだけど。

![image](https://user-images.githubusercontent.com/46134240/102341559-59af9900-3fdb-11eb-9bcf-c925255faaba.png)

8行目の最後にslotIDを記入してね

このfunctionに神器の効果を書いていくよ。まぁ、コメントの通りだね。

## 5. 基本的な情報
* [コーディング規則](convetion)にしたがってね

* 一時的にスコアを扱いたいときはobjective: `Temporary`を使ってね。  
  ※最後にresetを必ずしてね

* 一時的にstorageを扱いたいときはstorage: `asset:temp`を使ってね。  
  ※これも最後にremoveを必ずしてね

* tickを跨ぐスコアを使いたい場合はテンプレート生成時に`神器/テンプレート: 初期化処理`を選択してスコアボードを追加してね

* 神器でobject, tag, score_holderを定義する際はほかの神器と干渉しないように、名前の先頭に`${神器IDを36進数に変換した値}.`をつけてね  
神器IDが123の場合：123の36進数 = 3fなので、`3f.Owner`や`3f.Hit`などの命名にする  
36進数への変換は[ここ](https://www.muryou-tools.com/sinsuu-change.php)でできるよ

* 何らかの要因でforceloadチャンクを利用したい場合、10000 2 10000 ~ 10016 255 10016の範囲を使ってね。  
  10000 0(1) 10000にはシャルカーボックスがあるので注意。

* -1 -1 ~ 0 0は常にロードされてるけど描画に影響する物には使わないでね

### tickをまたぐ処理の実装の仕方
tickをまたぐ処理を実装したくなることがあると思うんだけど、そういう時は必ず1tickループのscheduleを使用してね

例:
```mcfunction
#> asset:sacred_treasure/example/trigger/3.main
#
# 神器のメイン処理部
#
# @within function asset:sacred_treasure/example/trigger/2.check_condition

# 基本的な使用時の処理(MP消費や使用回数の処理など)を行う auto/feet/legs/chest/head/mainhand/offhandを記載してね
    function asset:sacred_treasure/common/use/auto

# ここから先は神器側の効果の処理を書く
    summon falling_block ~ ~ ~ {Tags:["example"],BlockState:{Name:"minecraft:smoker",Properties:{lit:"true"}},Time:1}
# 煙を吐く
    function asset:sacred_treasure/example/trigger/3.1.smoke
```

```mcfunction
#> asset:sacred_treasure/example/trigger/3.1.smoke
#
# 煙を吐く
#
# @within function
#   asset:sacred_treasure/example/trigger/3.main
#   asset:sacred_treasure/example/trigger/3.1.smoke

# 喫煙者から煙を吐く
    execute as @e[type=falling_block,tag=example] at @s run particle smoke ~ ~ ~ 1 1 1 0.5 50
# 次tickの予約 //limit=1を付けることでif entityは軽量化が可能
    execute if entity @e[type=falling_block,tag=example,limit=1] run schedule function asset:sacred_treasure/example/trigger/3.1.smoke 1t
```


### storage: `asset:context`に入っている情報
`asset:context Items.…`を書き換えることでプレイヤーの神器の情報を書き換えることが可能だよ、必要に応じて使用してね。
```
asset:context
├ id
│ ├ auto : int | null
│ ├ mainhand : int | null
│ ├ offhand : int | null
│ ├ head : int | null
│ ├ chest : int | null
│ ├ legs : int | null
│ ├ feet : int | null
│ └ all (trigger equip/dis_equip限定)
│    ├ auto : int | null
│    ├ mainhand : int | null
│    ├ offhand : int | null
│    ├ head : int | null
│    ├ chest : int | null
│    ├ legs : int | null
│    └ feet : int | null
│
├ Items
│ ├ AutoSlot : string('mainhand' | 'offhand' | 'head' | 'chest' | 'legs' | 'feet') | null
│ ├ mainhand : Item | null
│ ├ offhand : Item | null
│ ├ head : Item | null
│ ├ chest : Item | null
│ ├ legs : Item | null
│ └ feet : Item | null
│
└ Inventory : Readonly Item[]
```

### テスト方法
1. ワールドに入って`function asset:sacred_treasure/<神器名>/give/2.give`を実行してね。

1. `function lib:debug/change_believe/<対応する神の名前>`を実行して対応する神への信仰を得てね。

  その他の方法: `function lib:debug/debug_privilege/`を実行してね。MPと信仰を無視して神器が使えるよ。

1. 本来の方法で神器を使ってね。

### 対象に～する
[API](api)のページを参照してね。

### いろいろ作りたくない！ coreになんかないの？
[Libraries](libraries)のページを参照してみてね。無かったらちぇんにメンション飛ばしてくれたら実装するかも。

## 6. Q & A
### Q. 神器が動かないんだけど:anger:
A. いろいろな理由があるけど、とりあえずgame outputを確認してみて

game outputはランチャーの設定から`ゲーム開始時に出力ログを開く(en: Open output log when games start)`にチェックをつけることで確認できるよ。

エラーが出てたらそれの通りに従ってみてね。エラーが出てなかったり、エラーの意味が分からないときはちぇんにメンション飛ばして聞いてみてね。

### Q. GitEmojiの使い方わからない><
A. PullRequestをmasterにmergeするときにこっちでつけるから使わなくても大丈夫。

### Q. この音だけPlaysoundで鳴らないんだけど？
A. 一部のSoundEventはリソースパックで無効化されています。  
代わりに音源ファイルを指定できるようになっているので、そちらに置き換えてください。
|   無効化されているSoundEvent    |     置き換え先     |
| :-----------------------------: | :----------------: |
| minecraft:entity.player.levelup | ogg:random.levelup |

### Q. 情報が足りないんだけど:anger:
A. いや本当にごめんなさい。足りない部分教えてくれたら優先して記述します。