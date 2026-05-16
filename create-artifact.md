- [1. 事前に済ませてね](#1-事前に済ませてね)
- [2. テンプレートを作成する](#2-テンプレートを作成する)
- [3. 神器の基本情報の設定](#3-神器の基本情報の設定)
    - [SlotID について](#slotid-について)
    - [slot: auto について](#slot-auto-について)
    - [トリガーのリスト](#トリガーのリスト)
    - [信仰のリスト](#信仰のリスト)
    - [消費アイテムの設定 (ConsumeItem)](#消費アイテムの設定-consumeitem)
    - [攻撃情報の書式](#攻撃情報の書式)
    - [Cooldown の種類](#cooldown-の種類)
    - [AttributeModifiers の UUID の形式](#attributemodifiers-の-uuid-の形式)
    - [Equipment.Effects / Equipment.Modifiers (装備時効果)](#equipmenteffects-equipmentmodifiers-装備時効果)
    - [DisabledFlag (各種チェックの無効化)](#disabledflag-各種チェックの無効化)
- [4. 神器の処理の記述](#4-神器の処理の記述)
  - [4.1. トリガーのイベントを受け取る](#41-トリガーのイベントを受け取る)
  - [4.2. 発動条件をチェックする](#42-発動条件をチェックする)
  - [4.3. 神器の効果を作る](#43-神器の効果を作る)
- [5. 基本的な情報](#5-基本的な情報)
  - [tick をまたぐ処理の実装の仕方](#tick-をまたぐ処理の実装の仕方)
  - [storage: `asset:context`に入っている情報](#storage-assetcontextに入っている情報)
  - [テスト方法](#テスト方法)
  - [対象に～する](#対象にする)
  - [いろいろ作りたくない！ core になんかないの？](#いろいろ作りたくない-core-になんかないの)
- [6. 装備系神器・フルセット防具の作り方](#6-装備系神器フルセット防具の作り方)
  - [6.1. 単発の装備神器](#61-単発の装備神器)
  - [6.2. フルセット防具](#62-フルセット防具)
  - [6.3. Modifier の注意点](#63-modifier-の注意点)
- [7. 高度なトピック](#7-高度なトピック)
  - [7.1. マルチトリガー神器の作り方](#71-マルチトリガー神器の作り方)
  - [7.2. トリガーで使えるタグ (Victim/Attacker/Healer/Receiver)](#72-トリガーで使えるタグ-victimattackerhealerreceiver)
  - [7.3. IsDoT / IsHoT のルール](#73-isdot-ishot-のルール)
- [8. Q & A](#8-q-a)
  - [Q. 神器が動かないんだけど:anger:](#q-神器が動かないんだけどanger)
  - [Q. GitEmoji の使い方わからない><](#q-gitemoji-の使い方わからない)
  - [Q. この音だけ Playsound で鳴らないんだけど？](#q-この音だけ-playsound-で鳴らないんだけど)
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

これでテンプレートが`Asset/data/asset/functions/artifact/<神器名>/~`に生成されてるはずだよ。

> note: slot が hotbar の神器を作る場合は「神器/テンプレート」は選択せず「神器/テンプレート(hotbar)」を選択してね。

> note: tick を跨ぐスコアを使いたい場合は、テンプレート生成時に`神器/テンプレート: 初期化処理`もチェックを付けてね。`~/0.load.mcfunction`が一緒に生成されて、そこで objective を定義できるよ。

## 3. 神器の基本情報の設定
> 注: ここから先基本的に function 名は下記のような省略した形で記載するよ
>
> `Asset/data/asset/functions/artifact/<神器名>/give/2.give.mcfunction` -> `~/give/2.give.mcf`

生成されたテンプレートの中に`~/give/2.give.mcf`って function があるはずだよ。中身はこんな感じ:

```mcfunction
#> asset:artifact/<神器名>/give/2.give
#
# 神器の作成部 ここでID等を定義する
#
# @user
# @within function asset:artifact/<神器名>/give/1.trigger

# 神器の説明や消費MPなどをここで設定する。
# 最後にasset:artifact/common/giveを実行することで入手可能。

# 神器のID (int) スプレッドシートの値を入れる
    data modify storage asset:artifact ID set value <神器ID>
# 神器のベースアイテム
    data modify storage asset:artifact Item set value 
# 神器の名前 (TextComponentString)
    data modify storage asset:artifact Name set value 
# 神器の説明文 (TextComponentString[])
    data modify storage asset:artifact Lore set value []
# 消費アイテム ({Item: TextComponent, Count: int, Extra?: TextComponent}) (オプション)
    # data modify storage asset:artifact ConsumeItem.Item set value '{"translate":"item.minecraft.stick"}'
    # data modify storage asset:artifact ConsumeItem.Count set value 1
    # data modify storage asset:artifact ConsumeItem.Extra set value 
# 使用回数 (int) (オプション)
    # data modify storage asset:artifact RemainingCount set value 
# 神器を発動できるスロット (string) Wikiを参照
    data modify storage asset:artifact Slot set value "<slot>"
# 神器のトリガー (string) Wikiを参照
    data modify storage asset:artifact Trigger set value 
# 神器の発動条件 (TextComponentString) (オプション)
    # data modify storage asset:artifact Condition set value 
# 攻撃に関する情報 -Damage量 (literal[]/literal) Wikiを参照 (オプション)
    # data modify storage asset:artifact AttackInfo.Damage set value [0,0]
# 攻撃に関する情報 -攻撃タイプ (string[]) Wikiを参照 (オプション)
    # data modify storage asset:artifact AttackInfo.AttackType set value [Physical,Magic]
# 攻撃に関する情報 -攻撃属性 (string[]) Wikiを参照 (オプション)
    # data modify storage asset:artifact AttackInfo.ElementType set value [Fire,Water,Thunder,None]
# 攻撃に関する情報 -防御無視 (boolean) Wikiを参照 (オプション)
    # data modify storage asset:artifact AttackInfo.BypassResist set value 
# 攻撃に関する情報 -範囲攻撃 (string) Wikiを参照 (オプション)
    # data modify storage asset:artifact AttackInfo.IsRangeAttack set value 
# 攻撃に関する情報 -攻撃範囲 (literal) Wikiを参照 (オプション)
    # data modify storage asset:artifact AttackInfo.AttackRange set value 
# MP消費量 (int) 
    # data modify storage asset:artifact MPCost set value 
# MP必要量 (int) (オプション)
    # data modify storage asset:artifact MPRequire set value 
# MP回復量 (int) 
    # data modify storage asset:artifact MPHealWhenHit set value 
# 神器のクールダウン (int) (オプション)
    # data modify storage asset:artifact LocalCooldown set value 
# 種別クールダウン ({Type: string, Duration: int}) (オプション)
    # data modify storage asset:artifact TypeCooldown.Type set value 
    # data modify storage asset:artifact TypeCooldown.Duration set value
# グローバルクールダウン (int) (オプション)
    # data modify storage asset:artifact SpecialCooldown set value 
# 扱える神 (string[]) Wikiを参照
    data modify storage asset:artifact CanUsedGod set value []
# カスタムNBT (NBTCompound) 追加で指定したいNBT (オプション)
    # data modify storage asset:artifact CustomNBT set value {}

# 神器の入手用function
    function asset:artifact/common/give
```

`<神器ID>` と `<slot>` はテンプレート生成時に自動で埋め込まれている。 その他の `… set value` の右側を、 下記の説明を読みながら埋めていってね。 テンプレートにコメントアウトされて並んでいる項目はオプションだから、 使うものだけコメントを外して値を書く。 テンプレートに無い項目もあるから、 必要なら自分で行を追加してね。

|             設定名             | 必須  |          設定する型           | 説明                                                                                       | 例                                                                                 |
| :----------------------------: | :---: | :---------------------------: | :----------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------- |
|               ID               |   o   |            Integer            | 神器の ID<br>スプレッドシートの ID 欄の物をそのまま入れてね                                   | `… value 1`                                                                        |
|              Item              |   o   |            ItemID             | 元となるアイテムの ID                                                                       | `… value "minecraft:glass"`                                                        |
|              Name              |   o   |         TextComponent         | 神器の名前<br>default で italic は設定されるよ                                                | `… value '{"text":"神器名","color":"green"}'`                                      |
|              Lore              |   o   |        TextComponent[]        | 神器の説明文<br>default で italic と color は設定されるよ                                       | `… value ['{"text":"1行目"}','{"text":"2行目"}']`                                  |
|            CostText            |   ×   |         TextComponent         | 消費アイテムに関する説明<br>表記については下記参照                                         | `… value '[{"translate":"item.minecraft.gunpower"},{"text":" x3"}]'`               |
|         RemainingCount         |   ×   |            Integer            | 使用回数<br>ここに書いた回数がそのまま使える回数だよ                                       | `… value 5`                                                                        |
|              Slot              |   o   |       String(下記参照)        | 発動する際のスロット<br>記述は SlotID について参照                                           | `… value "auto"`                                                                   |
|            Trigger             |   o   |       String(下記参照)        | 発動するトリガー<br>記述はトリガーのリスト参照                                             | `… value "onClick"`                                                                |
|           Condition            |   ×   |         TextComponent         | トリガー以外に発動条件がある場合、 Lore に追記される条件説明文<br>(右クリック・スニーク等トリガーで表現できる条件は不要) | `… value '{"text":"自身の体力が30%以下の時"}'`                                     |
|           AttackInfo           |   ×   |           Component           | 攻撃に関する情報<br>下記 6 つのサブキーごとに `data modify` で個別設定する形式<br>([攻撃情報の書式](#攻撃情報の書式)参照) | `data modify storage asset:artifact AttackInfo.Damage set value [10,20]` 等 |
|             MPCost             |   o   |            Integer            | MP 消費量                                                                                   | `… value 10`                                                                       |
|           MPRequire            |   ×   |            Integer            | MP 必要量<br>設定しなかった場合消費量と同じになるよ                                         | `… value 50`                                                                       |
|         MPHealWhenHit          |   ×   |            Integer            | 攻撃を当てる毎に回復する MP 量<br>DamageAPI で攻撃した分だけ加算されるよ                      | `… value 2`                                                                        |
|         LocalCooldown          |   ×   |            Integer            | 神器のクールダウン<br>tick で指定してね                                                     | `… value 80`                                                                       |
|          TypeCooldown          |   ×   | {Type: String, Duration: int} | 種別クールダウン<br>同じ Type の神器同士で Cooldown を共有するよ                               | `data modify storage asset:artifact TypeCooldown.Type set value "shortRange"` 等   |
|     SecondaryTypeCooldown      |   ×   | {Type: String, Duration: int} | 第二の種別クールダウン<br>TypeCooldown と同じ Type の候補から任意で指定可能<br>TypeCooldown と組み合わせて 2 系統の CD を同時に効かせたい時に使う | `data modify storage asset:artifact SecondaryTypeCooldown.Type set value "longRange"` 等 |
|        SpecialCooldown         |   ×   |            Integer            | 特殊クールダウン<br>これが設定されている神器は共通のクールダウンを持つよ<br>tick で指定してね | `… value 20`                                                                       |
|           CanUsedGod           |   o   |    String\[\]\(下記参照\)     | 使用することのできる信仰<br>記述は[信仰のリスト](#信仰のリスト)参照                        | `… value ["Flora","Nyaptov","Wi-ki"]`                                              |
|           Equipment            |   ×   |           Component           | 装備時の効果・補正(装備系神器のみ)<br>詳細は[6章](#6-装備系神器フルセット防具の作り方)参照 | `… value {Effects:[{ID:1,Visible:true,IsSetEffect:true}],Modifiers:[…]}`           |
|          DisabledFlag          |   ×   |           Component           | 各種チェック・処理の無効化フラグ<br>詳細は[DisabledFlag](#disabledflag-各種チェックの無効化)参照 | `… value {Check:{Believe:true}}`                                              |
|           CustomNBT            |   ×   |          NBTCompound          | 追加でアイテムに指定したい NBT<br>エンチャント等に使うよ                                    | `… value {tag:{Enchantments:[{id:"sharpness",lvl:1s}]}}`                           |

#### SlotID について
他の場所でも使われるけど ID はこの 9 つだよ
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

#### slot: auto について
auto は以下のトリガーが指定されてるとき、神器のスロットを自動で判別してくれるよ  
その他のトリガーを指定した時はエラーを出力するから気を付けてね。

* 人参棒クリック
* 飲食

#### トリガーのリスト
|           ID           | トリガー                 | 実装済 |      ID      | トリガー                                                           | 実装済 |
| :--------------------: | :----------------------- | :----: | :----------: | :----------------------------------------------------------------- | :----: |
|        onClick         | 右クリック               |   o    |    sneak     | スニーク                                                           |   o    |
|          shot          | 発射                     |   o    |   sneak1s    | 1 秒間スニーク                                                      |   o    |
|        itemUse         | 使用                     |   o    |   sneak2s    | 2 秒間スニーク                                                      |   o    |
|        onAttack        | Entity を攻撃             |   o    |   sneak3s    | 3 秒間スニーク                                                      |   o    |
|    onAttackByMelee     | Entity を近接攻撃         |   o    |   sneak4s    | 4 秒間スニーク                                                      |   o    |
|  onAttackByProjectile  | Entity を遠距離攻撃       |   o    |   sneak5s    | 5 秒間スニーク                                                      |   o    |
|        onDamage        | 被ダメージ               |   o    |   sneak10s   | 10 秒間スニーク                                                     |   o    |
|  onDamageFromExplode   | 被爆発ダメージ           |   o    |  keepSneak   | 0 秒以上スニーク                                                    |   o    |
|    onDamageFromBurn    | 被延焼ダメージ           |   o    | keepSneak1s  | 1 秒間以上スニーク                                                  |   o    |
|   onDamageFromEntity   | 被攻撃ダメージ           |   o    | keepSneak2s  | 2 秒間以上スニーク                                                  |   o    |
|   onDamageFromMelee    | 被近接ダメージ           |   o    | keepSneak3s  | 3 秒間以上スニーク                                                  |   o    |
| onDamageFromProjectile | 被遠距離ダメージ         |   o    | keepSneak4s  | 4 秒間以上スニーク                                                  |   o    |
|        onKilled        | Entity を撃破             |   o    | keepSneak5s  | 5 秒間以上スニーク                                                  |   o    |
|    onKilledByMelee     | Entity を近接攻撃で撃破   |   o    | keepSneak10s | 10 秒間以上スニーク                                                 |   o    |
|  onKilledByProjectile  | Entity を遠距離攻撃で撃破 |   o    |   passive    | 常時                                                               |   o    |
|       equipping        | 装備の着脱時             |   o    |    rejoin    | プレイヤーの再 join 時<br>必ず[ここ](RejoinRule)を読んで使用すること |   o    |

> note: `Trigger`の値はあくまで**Lore 表示用**だよ。実際にどのイベントで処理が動くかは、関数 tag(`#asset:artifact/attack`等)に登録した 1.trigger によって決まるから、ここの値と実装が必ずしも一致しなくても問題ないよ。  
> 1 個の神器で複数のトリガーを使いたい時は[マルチトリガー神器の作り方](#71-マルチトリガー神器の作り方)を参照。

#### 信仰のリスト
|   ID    | 神         |
| :-----: | :--------- |
|  Flora  | フローラ   |
|  Urban  | ウルバン   |
| Nyaptov | ニャプトフ |
|  Wi-ki  | ウィ=キ    |
|  Rumor  | ルーモア   |

`… value "ALL"`と書くことで`… value ["Flora","Urban","Nyaptov","Wi-ki","Rumor"]`を省略可能

#### 消費アイテムの設定 (ConsumeItem)
神器の使用時に消費するアイテムは `ConsumeItem` フィールドで指定する。 Lore には自動で `消費アイテム: <アイテム名> x <個数> (<追加表記>)` の形式で表示されるよ。

|         キー         |      型       | 必須  | 意味                                                |
| :------------------: | :-----------: | :---: | :-------------------------------------------------- |
|  `ConsumeItem.Item`  | TextComponent |   o   | 表示するアイテム名 (translate 形式で書く)           |
| `ConsumeItem.Count`  |      int      |   o   | 消費する個数 (Lore 表示用)                          |
| `ConsumeItem.Extra`  | TextComponent |   ×   | 追加表記 (例: 「 25%」「矢 x 1 」 等)。 ある時だけ Lore に括弧付きで併記される |

`Item` は TextComponent なので、 バニラアイテムは translate を使って書いてね :

* アイテム: `{"translate":"item.minecraft.<itemID>"}`
* ブロック: `{"translate":"block.minecraft.<itemID>"}`

##### 例: 骨粉 x 8 を消費するクワ (`0088.fertility_hoe`)
```mcfunction
data modify storage asset:artifact ConsumeItem.Item set value '{"translate":"item.minecraft.bone_meal"}'
data modify storage asset:artifact ConsumeItem.Count set value 8
```

##### 例: Extra に確率表記を追加 (`0005.musket_matchlock` の「 25%」表示)
```mcfunction
data modify storage asset:artifact ConsumeItem.Item set value '{"translate":"item.minecraft.gunpowder"}'
data modify storage asset:artifact ConsumeItem.Count set value 1
data modify storage asset:artifact ConsumeItem.Extra set value '"25%"'
```

##### 実際の消費処理
`ConsumeItem` は **Lore 表示専用** だよ。 実際にプレイヤーのインベントリからアイテムを引く処理は `3.main` 側で [`api:inventory/clear`](api#inventoryapi) を呼んで自分で行う必要がある。

```mcfunction
# 骨粉を 8 個消費する
data modify storage api: Argument.Target set value {id:"minecraft:bone_meal"}
data modify storage api: Argument.Amount set value 8
function api:inventory/clear
```

「個数が足りるかどうかだけチェック」 したい時は `Argument.Amount` を `0` で呼ぶ。 削除は走らず、 所持数が `$Return.Amount Lib` に返ってくるよ。 これを `2.check_condition` で使えば「アイテム不足なら発動失敗」 のロジックが組める。

#### 攻撃情報の書式
AttackInfo はサブキーごとに個別に `data modify storage asset:artifact AttackInfo.<キー> set value <値>` の形式で設定してね。テンプレート生成時にも各キーの`data modify`行がコメント付きで用意されているから、必要な行だけ有効化していく。

以下のうち 1 つでも設定されていたら残りは初期値が設定されるよ。

|     設定      |    パス例 (data modify)     |             型             | 説明                                                                                                                                                  | 未設定時の値               |
| :-----------: | :-------------------------- | :------------------------: | :---------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------- |
|    Damage     | `AttackInfo.Damage`         | Literal/[Literal, Literal] | ダメージ量<br>そのまま値(文字列も可)を入れるか<br>`[<最小>, <最大>]`の List にしてね<br>List を使う場合は List 内の型をそろえてね                          | `"???"`                    |
|  AttackType   | `AttackInfo.AttackType`     |          String[]          | AttackType<br>`[Physical,Magic]`の List にしてね                                                                                                        | `[Physical]`               |
|  ElementType  | `AttackInfo.ElementType`    |          String[]          | ElementType<br>`[Fire,Water,Thunder,None]`の List にしてね                                                                                              | `[None]`                   |
| BypassResist  | `AttackInfo.BypassResist`   |          Boolean           | 防御を貫通するか否か                                                                                                                                  | `0b`                       |
| IsRangeAttack | `AttackInfo.IsRangeAttack`  |           String           | 範囲攻撃/単体攻撃の種類<br>'never','probability','condition','every'<br>のいずれかを設定してね、それぞれ<br>単体,確率範囲,条件範囲,常時範囲を示すよ | `secret`(範囲-不明 と表示) |
|  AttackRange  | `AttackInfo.AttackRange`    |          Literal           | 攻撃範囲<br> お好みの値を入れてね                                                                                                                     | `不明`                     |

例:

* 固定 100 ダメージの火属性魔法非貫通ダメージ:
```mcfunction
data modify storage asset:artifact AttackInfo.Damage set value 100.0
data modify storage asset:artifact AttackInfo.AttackType set value [Magic]
data modify storage asset:artifact AttackInfo.ElementType set value [Fire]
data modify storage asset:artifact AttackInfo.BypassResist set value 0b
```

* 範囲 12.31~31.27 の火・水属性魔法貫通ダメージ:
```mcfunction
data modify storage asset:artifact AttackInfo.Damage set value [12.31,31.27]
data modify storage asset:artifact AttackInfo.AttackType set value [Magic]
data modify storage asset:artifact AttackInfo.ElementType set value [Fire,Water]
data modify storage asset:artifact AttackInfo.BypassResist set value 1b
```

* 範囲 5 ~ ∞の物理・火・雷属性貫通ダメージ:
```mcfunction
data modify storage asset:artifact AttackInfo.Damage set value ["5","∞"]
data modify storage asset:artifact AttackInfo.AttackType set value [Physical]
data modify storage asset:artifact AttackInfo.ElementType set value [Fire,Thunder]
data modify storage asset:artifact AttackInfo.BypassResist set value 1b
```

#### Cooldown の種類
神器の発動間隔を制御できるクールダウンには 4 種類あるよ。組み合わせて使うことも可能。

* **LocalCooldown**  
  そのアイテム個体にのみ Cooldown がかかるよ。同じ神器を 2 個持っていても別々の Cooldown になる。  
  `… value <tick数>`の形式で指定してね。
* **TypeCooldown (種別クールダウン)**  
  同じ`Type`を持つ神器同士で Cooldown を共有するよ。例えば`shortRange`を指定した A 神器を使うと、`shortRange`を指定した B 神器も Cooldown に入る。  
  ```mcfunction
  data modify storage asset:artifact TypeCooldown.Type set value "shortRange"
  data modify storage asset:artifact TypeCooldown.Duration set value 10
  ```
  種別の選択肢: `"shortRange"` (近接系) / `"longRange"` (遠距離系) / `"summon"` (召喚系) / `"heal"` (回復系)

* **SecondaryTypeCooldown (第二の種別クールダウン)**  
  TypeCooldown と同じ仕組みの第二の種別 CD 。同じ種別の選択肢 (`shortRange`/`longRange`/`summon`/`heal`) から任意で指定可能。 TypeCooldown と組み合わせて、 1 つの神器に 2 系統の CD を同時に効かせたい時に使う。  
  ```mcfunction
  data modify storage asset:artifact SecondaryTypeCooldown.Type set value "longRange"
  data modify storage asset:artifact SecondaryTypeCooldown.Duration set value 80
  ```
  例: `0295.call_elemental_familiar` (エレメンタル・ファミリア召喚) では、主 CD で`summon` 600tick (他の召喚系神器の長 CD)、副 CD で`longRange` 80tick (他の遠距離系神器の短 CD) を併用している。
* **SpecialCooldown**  
  そのワールド全体で、 SpecialCooldown を持つ神器全てに同時に Cooldown がかかるよ。プレイヤー単位ではなくサーバー単位。  
  bossbar で残り時間が表示される。  
  `… value <tick数>`の形式で指定してね。

#### AttributeModifiers の UUID の形式
`UUID:[I;1,1,神器ID,Attributeの対応SlotNo]`の形式で書いてね

|   Slot   | SlotNo |
| :------: | :----- |
| mainhand | 1      |
| offhand  | 2      |
|   feet   | 3      |
|   legs   | 4      |
|  chest   | 5      |
|   head   | 6      |
|  hotbar  | 7      |

例: `'{…,UUID:[I;1,1,164,2],Slot:"offhand"}'`

Slot 指定なし(Any)は干渉するから**使わないでね**

複数のスロットに効果を適用したい場合は、**個別にスロット指定してね**

#### Equipment.Effects / Equipment.Modifiers (装備時効果)
装備系神器(`equipping`を主トリガーとする神器)では、`Equipment`フィールドで装備中の効果と能力補正を定義できるよ。詳しい使い方は[6章](#6-装備系神器フルセット防具の作り方)を見てね。ここではフィールドの形式だけ紹介。

##### Equipment.Effects
装備中に付与する EffectAsset の ID 一覧。

```mcfunction
data modify storage asset:artifact Equipment.Effects set value [{ID:233,Visible:true,IsSetEffect:true}]
```

|     キー      |   型    | 必須  | 意味                                                                                       |
| :-----------: | :-----: | :---: | :----------------------------------------------------------------------------------------- |
|     `ID`      |   int   |   o   | 装備時に付与する EffectAsset の ID                                                            |
|   `Visible`   | boolean |   o   | エフェクト一覧 UI に表示するかどうか                                                         |
| `IsSetEffect` | boolean |   ×   | Lore に「[セット効果]」のラベルを表示するかのフラグ<br>表示用なのでセット成立判定とは独立だよ |

##### Equipment.Modifiers
装備中に付与する能力補正の配列。`Equipment.Effects`と違って、こっちは即座に補正値として加算されるよ。

```mcfunction
data modify storage asset:artifact Equipment.Modifiers set value []
data modify storage asset:artifact Equipment.Modifiers append value {Type:"attack/thunder",Amount:0.01d,Operation:"multiply_base"}
data modify storage asset:artifact Equipment.Modifiers append value {Type:"defense/thunder",Amount:0.02d,Operation:"multiply_base"}
```

|       キー       |   型   | 必須  | 意味                                                                |
| :--------------: | :----: | :---: | :------------------------------------------------------------------ |
|      `Type`      | string |   o   | 補正対象 (下記参照)                                                 |
|     `Amount`     | double |   o   | 補正値                                                              |
|   `Operation`    | string |   o   | `"add"` / `"multiply_base"` / `"multiply"` のいずれか               |
| `StackReduction` | double |   ×   | スタック時の減衰率<br>フルセット時に補正が単純 4 倍になるのを抑制する用 |

`Type`に指定できる値は[ModifierAPI](api#modifierapi)の「補正対象」と同じだよ。例: `attack/base`、`attack/physical`、`defense/thunder`、`heal`、`mp_heal`、`max_health`、`max_mp` 等。

`Operation`の使い分けは[Operationの注意点](#63-modifier-の注意点)を参照。

#### DisabledFlag (各種チェックの無効化)
通常、神器の使用時には信仰・ CD ・ MP が自動でチェックされて、引っかかると失敗メッセージが表示されるよ。これを神器単位で個別に無効化したい時は`DisabledFlag`を使ってね。

形式:
```mcfunction
data modify storage asset:artifact DisabledFlag set value {Check:{Believe:true,BelieveMessage:true},Use:{ItemUpdate:true}}
```

##### Check 側 (`DisabledFlag.Check`)
発動条件チェック (`common/check_condition/<slot>`) の各検査を無効化する。

|             キー             | 効果                                                                                |
| :--------------------------: | :---------------------------------------------------------------------------------- |
|         `Believe`            | 信仰チェックをスキップ                                                              |
|     `BelieveMessage`         | 信仰チェック失敗時の「現在の信仰では使えないようだ...」メッセージを非表示          |
|       `LocalCooldown`        | LocalCooldown チェックをスキップ                                                     |
|         `CDMessage`          | CD チェック失敗時の「クールダウンが終わっていません。」メッセージを非表示          |
|      `SpecialCooldown`       | SpecialCooldown チェックをスキップ                                                   |
|       `TypeCooldown`         | TypeCooldown チェックをスキップ                                                      |
|   `SecondaryTypeCooldown`    | SecondaryTypeCooldown チェックをスキップ                                             |
|        `MPRequire`           | MP チェックをスキップ                                                                |
|         `MPMessage`          | MP チェック失敗時の「 MP が足りない！」メッセージを非表示                              |

##### Use 側 (`DisabledFlag.Use`)
使用時処理 (`common/use/<slot>`) の挙動を抑制する。

|      キー      | 効果                                                                       |
| :------------: | :------------------------------------------------------------------------- |
|  `ItemUpdate`  | アイテム NBT の更新(Lore 再生成・ LatestUsedTick 更新等)をスキップ        |
|  `BreakSound`  | RemainingCount を使い切った時の破壊音 (`entity.item.break`) を鳴らさない    |

##### よくある使い方
* セット効果用の副神器で、本体側で CD/MP 管理してるからこの神器ではチェック不要 → `Check`を全部`true`に
* 通常のメッセージは出したくないけど挙動は通常通り → `BelieveMessage`/`CDMessage`/`MPMessage`を`true`に
* アイテム更新でちらつく演出を避けたい → `Use.ItemUpdate:true`
* 残量切れの破壊音を消したい → `Use.BreakSound:true`

## 4. 神器の処理の記述
### 4.1. トリガーのイベントを受け取る
神器のトリガーには専用の関数 tag(`#asset:artifact/attack`等)があって、 トリガーが発火すると **そのトリガーを使う全ての神器の 1.trigger が一斉に呼ばれる** 仕組みになっているよ。だから「今は自分の神器の番か」を最初にチェックして、該当する時だけ次の処理(`2.check_condition`)に進める必要がある。

テンプレート生成で作られた`~/trigger/1.trigger.mcf`がそれ。中身はこんな感じ:
```mcfunction
#> asset:artifact/<神器名>/trigger/1.trigger
#
# 指定したイベントタイミングで実行されるfunction
#
# @within tag/function asset:artifact/**

# storage asset:contextの<slot>に装備している神器のIDが入っているので比較し、~/2.check_condition.mcfunctionを実行する
    execute if data storage asset:context id{<slot>:<神器ID>} run function asset:artifact/<神器名>/trigger/2.check_condition
```

`<slot>`と`<神器ID>`は、**テンプレート生成時に入力した値が自動的に埋め込まれている**から、基本的にここを手動で触る必要はないよ。

#### 手動編集が必要になるケース
* `2.give`で設定した ID を後から変更した → `1.trigger`の`id{...}`内の ID も忘れずに合わせて修正
* マルチトリガーで追加の`1.trigger`を自分で書く → [マルチトリガー神器の作り方](#71-マルチトリガー神器の作り方)参照

### 4.2. 発動条件をチェックする
`1.trigger`で自分の神器の番だと確認したら、次は「**今この神器を発動できる状態か**」を検査するのがこの`2.check_condition`の役割。 MP は足りているか、 CD が終わっているか、信仰条件を満たしているか、 アイテム残量はあるか…といった発動可否の判定をここでまとめてやるよ。

テンプレート生成で作られた`~/trigger/2.check_condition.mcf`の中身はこんな感じ:

```mcfunction
#> asset:artifact/<神器名>/trigger/2.check_condition
#
# 神器の発動条件をチェックします
#
# @within function asset:artifact/<神器名>/trigger/1.trigger

# 神器の基本的な条件の確認を行うfunction、成功している場合CanUsedタグが付く
    function asset:artifact/common/check_condition/<slot>
# 他にアイテム等確認する場合はここに書く
    
# CanUsedタグをチェックして3.main.mcfunctionを実行する
    execute if entity @s[tag=CanUsed] run function asset:artifact/<神器名>/trigger/3.main
```

`<slot>`は**テンプレート生成時に自動で埋め込まれている**から、基本的にここを手動で触る必要はないよ。

#### 自動チェックの流れ
`common/check_condition/<slot>`が呼ばれると、 内部で以下が順番にチェックされる:

1. 信仰チェック (`CanUsedGod` と現在の信仰の一致)
2. LocalCooldown (個体 CD)
3. SpecialCooldown (グローバル CD)
4. TypeCooldown / SecondaryTypeCooldown (種別 CD)
5. MPRequire (MP 不足)

全部通れば`@s`に`CanUsed`タグが付与される。 どれかで失敗すれば`CanUsed`タグは付かず、 同時に「現在の信仰では使えないようだ...」「クールダウンが終わっていません。」「 MP が足りない！」 等のメッセージが`tellraw`で表示される (失敗種別ごとにレート制限あり)。

各チェックを個別に無効化したい時は[DisabledFlag](#disabledflag-各種チェックの無効化)を参照。

#### 追加のチェックを書きたい時
信仰・ CD ・ MP 以外の独自の発動条件 (例: 雨が降ってる時のみ、 特定アイテムを持っている時のみ等) を加えたい場合は、 テンプレートのコメント `# 他にアイテム等確認する場合はここに書く` の下に書いていく。

書き方の鉄則 :
* `common/check_condition/<slot>`の **後** に書く (= 既に`CanUsed`タグが付いている前提で動かす)
* 追加条件を満たさない場合は`tag @s remove CanUsed`で`CanUsed`タグを剥がす
* `execute if entity @s[tag=CanUsed] ...`で条件を絞ることで、 すでに失敗判定されている時の余計な検査を避けられる

例: 雨が降ってる時しか使えない神器
```mcfunction
# 基本チェック (信仰・CD・MP)
    function asset:artifact/common/check_condition/mainhand

# 追加チェック: 雨が降ってないなら CanUsed をはがす
    execute if entity @s[tag=CanUsed] unless predicate lib:weather/is_raining run tag @s remove CanUsed

# CanUsedが残っていれば3.mainへ
    execute if entity @s[tag=CanUsed] run function asset:artifact/<神器名>/trigger/3.main
```

#### 自動チェックを部分的にスキップしたい時
[DisabledFlag](#disabledflag-各種チェックの無効化)で個別の検査を無効化できるよ。`2.check_condition`の中で動的にフラグを立てて、`common/check_condition/<slot>`に渡すこともできる。

```mcfunction
# このトリガーに限り信仰チェックだけスキップしたい
    data modify storage asset:artifact DisabledCheckFlag set value {Believe:true}
    function asset:artifact/common/check_condition/mainhand
```

### 4.3. 神器の効果を作る
`2.check_condition`を通過した = 発動可と判定された後に呼ばれるのがこの`3.main`。 ここに **神器の実際の効果** (ダメージを与える、 召喚する、 演出を出す等) を書いていくよ。

テンプレート生成で作られた`~/trigger/3.main.mcf`の中身はこんな感じ:

```mcfunction
#> asset:artifact/<神器名>/trigger/3.main
#
# 神器のメイン処理部
#
# @within function asset:artifact/<神器名>/trigger/2.check_condition

# 基本的な使用時の処理(MP消費や使用回数の処理など)を行う
    function asset:artifact/common/use/<slot>

# ここから先は神器側の効果の処理を書く
    say test: <神器名>
```

`<slot>`は**テンプレート生成時に自動で埋め込まれている**から、基本的にここを手動で触る必要はないよ。

#### `common/use/<slot>`がやってくれること
冒頭で呼んでいる`common/use/<slot>`が、 神器使用時の「消費系の後片付け」 を全部まとめて引き受けてくれる :

* MP 消費
* LocalCooldown / TypeCooldown / SecondaryTypeCooldown / SpecialCooldown の開始
* RemainingCount のデクリメント (残り使用回数を減らす)
* `LatestUsedTick` の更新 (= 個体の最終使用 tick を記録、 LocalCD 判定で使う)
* アイテム本体の NBT 更新 (Lore 再生成等)

つまり制作者は、 `common/use/<slot>`の **後ろ** に「神器が何をするか」 だけ書けば、 消費周りは勝手に管理されるってこと。

#### 制作者が書くのは「ここから下」
テンプレートで `say test: <神器名>` が仮置きされている行を消して、 自分の神器の効果に置き換えていく。 ダメージを与える、 エンティティを召喚する、 particle や playsound で演出を出す、 等々。 ライブラリや API を使う時は :

* ダメージ : [DamageAPI](api#damageapi)
* 回復 : [HealAPI](api#healapi)
* 召喚 : [Mob召喚](api#mob-api) / [Object召喚](api#object-api)
* 補正の追加 : [ModifierAPI](api#modifierapi)
* よく使う処理 (乱数、 当たり判定、 移動等) : [Libraries](libraries)

#### 重要な注意点
* `common/use/<slot>`を **呼び忘れると MP/CD が消費されずに無限連打できる** ので、 通常は`3.main`の冒頭で必ず呼ぶこと。 テンプレートには最初から書いてあるので消さないように
* 副トリガー (マルチトリガー神器の追加効果側) で、 すでに主トリガーで消費が済んでいる場合は意図的に`common/use/<slot>`を呼ばずに書く設計もあるよ。 詳しくは[マルチトリガー神器の作り方](#71-マルチトリガー神器の作り方)参照
* tick を跨ぐ処理 (持続効果・遅延発動など) を書きたい時は[5.tickをまたぐ処理の実装の仕方](#tick-をまたぐ処理の実装の仕方)を参照

## 5. 基本的な情報
* [コーディング規則](convetion)にしたがってね

* 一時的にスコアを扱いたいときは objective: `Temporary`を使ってね。  
  ※最後に reset を必ずしてね

* 一時的に storage を扱いたいときは storage: `asset:temp`を使ってね。  
  ※これも最後に remove を必ずしてね

* tick を跨ぐスコアを使いたい場合はテンプレート生成時に`神器/テンプレート: 初期化処理`を選択してスコアボードを追加してね

* 神器で object, tag, score_holder を定義する際はほかの神器と干渉しないように、名前の先頭に`${神器IDを36進数に変換した値}.`をつけてね  
神器 ID が 123 の場合： 123 の 36 進数 = 3f なので、`3f.Owner`や`3f.Hit`などの命名にする  
36 進数への変換は[ここ](https://www.muryou-tools.com/sinsuu-change.php)でできるよ

* 何らかの要因で forceload チャンクを利用したい場合、 10000 2 10000 ~ 10016 255 10016 の範囲を使ってね。  
  10000 0(1) 10000 にはシャルカーボックスがあるので注意。

* -1 -1 ~ 0 0 は常にロードされてるけど描画に影響する物には使わないでね

### tick をまたぐ処理の実装の仕方
tick をまたぐ処理を実装したくなることがあると思うんだけど、そういう時は必ず 1tick ループの schedule を使用してね

例:
```mcfunction
#> asset:artifact/example/trigger/3.main
#
# 神器のメイン処理部
#
# @within function asset:artifact/example/trigger/2.check_condition

# 基本的な使用時の処理(MP消費や使用回数の処理など)を行う
    function asset:artifact/common/use/auto

# ここから先は神器側の効果の処理を書く
    summon falling_block ~ ~ ~ {Tags:["example"],BlockState:{Name:"minecraft:smoker",Properties:{lit:"true"}},Time:1}
# 煙を吐く
    function asset:artifact/example/trigger/3.1.smoke
```

```mcfunction
#> asset:artifact/example/trigger/3.1.smoke
#
# 煙を吐く
#
# @within function
#   asset:artifact/example/trigger/3.main
#   asset:artifact/example/trigger/3.1.smoke

# 喫煙者から煙を吐く
    execute as @e[type=falling_block,tag=example] at @s run particle smoke ~ ~ ~ 1 1 1 0.5 50
# 次tickの予約 //limit=1を付けることでif entityは軽量化が可能
    execute if entity @e[type=falling_block,tag=example,limit=1] run schedule function asset:artifact/example/trigger/3.1.smoke 1t
```


### storage: `asset:context`に入っている情報
神器の処理中に参照できるコンテキスト情報。一部はトリガーが該当する時のみセットされるよ。

#### 全トリガー共通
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

`asset:context Items.…`を書き換えることで、プレイヤーが装備中の神器の情報を変更できるよ。必要に応じて使用してね。

#### トリガー別の追加情報
該当トリガーが発火している間だけ存在するフィールド。

##### `attack/*` トリガー
攻撃者は常に神器を使用したプレイヤー (`@s`) なので、 `From` フィールドは存在しない。

```
asset:context Attack : {
    To        : int[],        # 攻撃対象の MobUUID 配列
    Amounts   : double[],     # 各対象に与えるダメージ
    Amount    : double,       # Amounts の最大値 (foreach で自動計算される)
    Type      : string,       # "vanilla_melee" / "vanilla_projectile" / "vanilla_explosion"
    IsVanilla : boolean,      # バニラ起因の攻撃か (api:damage/ 経由なら false)
    IsDoT     : boolean       # 継続ダメージ判定
}
```
`IsDoT` の詳細は [IsDoT / IsHoT のルール](#73-isdot-ishot-のルール) を参照。

##### `damage/*` トリガー
`From` は **Mob 起因の被ダメージ時のみ** 存在する。 奈落・落下・自然ダメージ等の source なしダメージでは未設定。

```
asset:context Damage : {
    From?     : int,          # 攻撃元の MobUUID (Mob 起因の時のみ存在)
    Type      : string,       # "vanilla_melee" / "vanilla_drowning" / "vanilla_projectile"
                              # "vanilla_explosion" / "vanilla_fire" / "vanilla_freezing"
                              # "vanilla_lightning" / "vanilla_other"
    Amount    : double,       # 受けたダメージ量
    Blocked   : boolean,      # シールド等でブロックしたか
    IsVanilla : boolean,      # バニラ起因か (api:damage/ 経由なら false)
    IsDoT     : boolean
}
```

##### `heal` トリガー
回復元は常に神器を使用したプレイヤー (`@s`) なので、 `From` フィールドは存在しない。

```
asset:context Heal : {
    To      : int[],          # 回復対象の UserID 配列
    Amounts : double[],       # 各対象への回復量
    Amount  : double,         # Amounts の最大値 (foreach で自動計算)
    IsHoT   : boolean         # 継続回復判定
}
```

##### `receive_heal` トリガー
`From` は **ヒール元プレイヤーの UserID**。 プレイヤー間の回復時に入る。

```
asset:context ReceiveHeal : {
    From?   : int,            # 回復元プレイヤーの UserID
    Amount  : double,
    IsHoT   : boolean
}
```

##### `killed/*` トリガー
```
asset:context Killed : {
    Target : Entity関連の情報 (詳細は実装側で参照)
}
```

##### `shot` トリガー
```
asset:context Shot : {
    Arrow : Entity関連の情報
}
```

### テスト方法
1. ワールドに入って`function asset:artifact/<神器名>/give/2.give`を実行してね。

1. `function debug/change_believe/<対応する神の名前>`を実行して対応する神への信仰を得てね。

  その他の方法: `function debug/debug_privilege/`を実行してね。 MP と信仰を無視して神器が使えるよ。

1. 本来の方法で神器を使ってね。

### 対象に～する
[API](api)のページを参照してね。

### いろいろ作りたくない！ core になんかないの？
[Libraries](libraries)のページを参照してみてね。無かったら質問してくれたら実装するかも。

## 6. 装備系神器・フルセット防具の作り方
`Trigger:"equipping"`を指定する装備系神器は、`Equipment`フィールドを使って装備中の効果と能力補正を表現するよ。 1 部位だけの単発装備でも、 4 部位そろえてフルセットにするのでも、書き方の基本は同じ。

### 6.1. 単発の装備神器
1 部位の装備で完結する神器の例。`Equipment.Effects`で装備中エフェクトを付与、`Equipment.Modifiers`で能力補正を加算するパターン。

#### 例: エレキヘルム (`0632.elec_helm`、 head 装備、 雷属性攻防+1%)

```mcfunction
#> asset:artifact/0632.elec_helm/give/2.give
#
# 神器の作成部 ここでID等を定義する
#
# @user
# @within function asset:artifact/0632.elec_helm/give/1.trigger

# 神器の説明や消費MPなどをここで設定する。
# 最後にasset:artifact/common/giveを実行することで入手可能。

# 神器のID (int) スプレッドシートの値を入れる
    data modify storage asset:artifact ID set value 632
# 神器のベースアイテム
    data modify storage asset:artifact Item set value "minecraft:leather_helmet"
# 神器の名前 (TextComponentString)
    data modify storage asset:artifact Name set value '{"text":"エレキヘルム","color":"yellow"}'
# 神器の説明文 (TextComponentString[])
    data modify storage asset:artifact Lore set value []
# 消費アイテム ({Item: TextComponent, Count: int, Extra?: TextComponent}) (オプション)
    # data modify storage asset:artifact ConsumeItem.Item set value
    # data modify storage asset:artifact ConsumeItem.Count set value
    # data modify storage asset:artifact ConsumeItem.Extra set value
# 使用回数 (int) (オプション)
    # data modify storage asset:artifact RemainingCount set value
# 神器を発動できるスロット (string) Wikiを参照
    data modify storage asset:artifact Slot set value "head"
# 神器のトリガー (string) Wikiを参照
    data modify storage asset:artifact Trigger set value "equipping"
# 神器の発動条件 (TextComponentString) (オプション)
    # data modify storage asset:artifact Condition set value
# 攻撃に関する情報 -Damage量 (literal[]/literal) Wikiを参照 (オプション)
    # data modify storage asset:artifact AttackInfo.Damage set value [0,0]
# 攻撃に関する情報 -攻撃タイプ (string[]) Wikiを参照 (オプション)
    # data modify storage asset:artifact AttackInfo.AttackType set value [Physical,Magic]
# 攻撃に関する情報 -攻撃属性 (string[]) Wikiを参照 (オプション)
    # data modify storage asset:artifact AttackInfo.ElementType set value [Fire,Water,Thunder,None]
# 攻撃に関する情報 -防御無視 (boolean) Wikiを参照 (オプション)
    # data modify storage asset:artifact AttackInfo.BypassResist set value
# 攻撃に関する情報 -範囲攻撃 (string) Wikiを参照 (オプション)
    # data modify storage asset:artifact AttackInfo.IsRangeAttack set value
# 攻撃に関する情報 -攻撃範囲 (literal) Wikiを参照 (オプション)
    # data modify storage asset:artifact AttackInfo.AttackRange set value
# MP消費量 (int)
    data modify storage asset:artifact MPCost set value 0
# MP必要量 (int) (オプション)
    # data modify storage asset:artifact MPRequire set value
# 神器のクールダウン (int) (オプション)
    # data modify storage asset:artifact LocalCooldown set value
# 種別クールダウン ({Type: string, Duration: int}) (オプション)
    # data modify storage asset:artifact TypeCooldown.Type set value
    # data modify storage asset:artifact TypeCooldown.Duration set value
# グローバルクールダウン (int) (オプション)
    # data modify storage asset:artifact SpecialCooldown set value
# 装備時効果 ({ID: int, Visible: boolean}[]) (オプション)
    data modify storage asset:artifact Equipment.Effects set value [{ID:235,Visible:true,IsSetEffect:true}]
# 装備時ステータス補正 ({Type: string, Amount: double, Operation: string, StackReduction?: double}[]) (オプション)
    data modify storage asset:artifact Equipment.Modifiers set value []
    data modify storage asset:artifact Equipment.Modifiers append value {Type:"attack/thunder",Amount:0.01d,Operation:"multiply_base"}
    data modify storage asset:artifact Equipment.Modifiers append value {Type:"defense/thunder",Amount:0.02d,Operation:"multiply_base"}
# 扱える神 (string[]) Wikiを参照
    data modify storage asset:artifact CanUsedGod set value ["Flora", "Urban", "Nyaptov", "Wi-ki"]
# カスタムNBT (NBTCompound) 追加で指定したいNBT (オプション)
    data modify storage asset:artifact CustomNBT set value {HideFlags:68,display:{color:16776960},Unbreakable:1b,AttributeModifiers:[{AttributeName:"generic.armor",Name:"generic.armor",Amount:2,Operation:0,UUID:[I;1,1,632,6],Slot:"head"},{AttributeName:"generic.armor_toughness",Name:"generic.armor_toughness",Amount:0.5,Operation:0,UUID:[I;1,1,632,6],Slot:"head"}]}

# 神器の入手用function
    function asset:artifact/common/give
```

#### `equipping`時の `3.main` の書き方
`Trigger:"equipping"`の神器は、`Equipment`の効果(Effects/Modifiers)が**自動で適用**されるので、`3.main`に何も書かなくていい場合が多いよ。装着時の SE 再生や特殊な初期化処理がある時だけ書く。

```mcfunction
#> asset:artifact/0632.elec_helm/trigger/3.main
#
# @within function asset:artifact/0632.elec_helm/trigger/2.check_condition

# 装着SE
    playsound block.beacon.activate player @s ~ ~ ~ 0.5 1.5
```

### 6.2. フルセット防具
頭・胴・脚・足の 4 部位そろえた時だけ追加効果が発動する「フルセット効果」を作る場合は、神器側だけじゃなくて**EffectAsset の仕組み**を組み合わせて実現するよ。

#### 仕組みの概要
1. 4 部位それぞれの`Equipment.Effects[].ID`を**同じ EffectAsset の ID**にする
2. 対応する EffectAsset の`MaxStack`を`4`に設定する
3. EffectAsset の`given/.mcfunction`で「`Stack:4`なら追加処理」を書く

これでプレイヤーが装備するたびに Effect の Stack が +1 され、 4 になった瞬間にフルセット効果が発動する。 1 部位脱げば Stack が減ってフルセット効果も解除される、 という流れ。

#### 例: フレイムアーマーセット (EffectAsset ID 233 / 神器 624,625,626,627)

##### 4 部位の神器側 (`asset:artifact/0624.flame_helm` 〜 `0627.flame_boots`)
それぞれの`give/2.give`で、 **同じ Equipment.Effects[].ID を指定** する。 head 側の実物がこれ:

```mcfunction
#> asset:artifact/0624.flame_helm/give/2.give
#
# 神器の作成部 ここでID等を定義する
#
# @user
# @within function asset:artifact/0624.flame_helm/give/1.trigger

# 神器の説明や消費MPなどをここで設定する。
# 最後にasset:artifact/common/giveを実行することで入手可能。

# 神器のID (int) スプレッドシートの値を入れる
    data modify storage asset:artifact ID set value 624
# 神器のベースアイテム
    data modify storage asset:artifact Item set value "minecraft:leather_helmet"
# 神器の名前 (TextComponentString)
    data modify storage asset:artifact Name set value '{"text":"フレイムヘルム","color":"red"}'
# 神器の説明文 (TextComponentString[])
    data modify storage asset:artifact Lore set value []
# 神器を発動できるスロット (string) Wikiを参照
    data modify storage asset:artifact Slot set value "head"
# 神器のトリガー (string) Wikiを参照
    data modify storage asset:artifact Trigger set value "equipping"
# MP消費量 (int)
    data modify storage asset:artifact MPCost set value 0
# 装備時効果 ({ID: int, Visible: boolean}[]) (オプション)
    data modify storage asset:artifact Equipment.Effects set value [{ID:233,Visible:true,IsSetEffect:true}]
# 装備時ステータス補正 ({Type: string, Amount: double, Operation: string, StackReduction?: double}[]) (オプション)
    data modify storage asset:artifact Equipment.Modifiers set value []
    data modify storage asset:artifact Equipment.Modifiers append value {Type:"attack/fire",Amount:0.01d,Operation:"multiply_base"}
    data modify storage asset:artifact Equipment.Modifiers append value {Type:"defense/fire",Amount:0.02d,Operation:"multiply_base"}
# 扱える神 (string[]) Wikiを参照
    data modify storage asset:artifact CanUsedGod set value ["Urban", "Nyaptov", "Rumor"]
# カスタムNBT (NBTCompound) 追加で指定したいNBT (オプション)
    data modify storage asset:artifact CustomNBT set value {HideFlags:68,display:{color:16720899},Unbreakable:1b,AttributeModifiers:[{AttributeName:"generic.armor",Name:"generic.armor",Amount:2,Operation:0,UUID:[I;1,1,624,6],Slot:"head"},{AttributeName:"generic.armor_toughness",Name:"generic.armor_toughness",Amount:0.5,Operation:0,UUID:[I;1,1,624,6],Slot:"head"}]}

# 神器の入手用function
    function asset:artifact/common/give
```

`0625.flame_armor` (chest) / `0626.flame_leggings` (legs) / `0627.flame_boots` (feet) も同じ要領で書く。 各部位で `Slot` と `CustomNBT` の `Slot`/`UUID[3]` (神器 ID) は変える必要があるけど、 **Equipment.Effects[].ID は 4 部位とも同じ 233** にすること。

##### EffectAsset 側 (`asset:effect/0233.flame_armor`)
4 部位の集計を担当する EffectAsset 。`MaxStack`を`4`にすることで、 装備数=Stack 数で自動カウントできる。 実物の register :

```mcfunction
#> asset:effect/0233.flame_armor/register
#
# Effectのデータを指定
#
# @within function asset:effect/0233.flame_armor/_/register

# ExtendsSafe (boolean) (default = false)
    # data modify storage asset:effect ExtendsSafe set value true
# ID (int)
    data modify storage asset:effect ID set value 233
# 名前 (TextComponentString)
    data modify storage asset:effect Name set value '{"text":"フレイムアーマー","color":"red"}'
# 説明文 (TextComponentString[])
    data modify storage asset:effect Description set value ['{"text":"火攻撃 +2%","color":"green"}','{"text":"火耐性 +2%","color":"green"}']
# 効果時間 (int) (default = API || error)
    data modify storage asset:effect Duration set value 2147483647
# スタックの操作方法 (default = API || "replace")
    data modify storage asset:effect StackOperation set value "forceReplace"
# 最大スタック (int) (default = 2147483647)
    data modify storage asset:effect MaxStack set value 4
# 悪い効果か否か (boolean)
    data modify storage asset:effect IsBadEffect set value false
# 死亡時のエフェクトの処理 (default = "remove")
    data modify storage asset:effect ProcessOnDied set value "keep"
# 消すのに必要なレベル (int) (default = 1)
    data modify storage asset:effect RequireClearLv set value 3
# エフェクトをUIに表示するか (boolean) (default = true)
    data modify storage asset:effect Visible set value false
```

##### EffectAsset の`given/.mcfunction` でフルセット判定
初回付与時。 `Stack:4` (= 4 部位全装備済み) のときのみフルセット効果発動 + 次回 re-given のために `PrevStack` を Field に保存する。

```mcfunction
#> asset:effect/0233.flame_armor/given/
#
# Effectが付与された時の処理
#
# @within function asset:effect/0233.flame_armor/_/given

# フルセット効果を付与
    execute if data storage asset:context {Stack:4} run function asset:effect/0233.flame_armor/fullset/equip

# スタックを記録
    data modify storage asset:context this.PrevStack set from storage asset:context Stack
```

##### `re-given/.mcfunction` で監視
スタック変化のたびに呼ばれる。 `PreviousField.PrevStack` (前回保存した値) と現在の `Stack` を比較して、 フルセット成立 / 崩壊のエッジを検出する。

```mcfunction
#> asset:effect/0233.flame_armor/re-given/
#
# Effectが上書きされた時の処理
#
# @within function asset:effect/0233.flame_armor/_/re-given

# フルセット効果を削除
    execute if data storage asset:context PreviousField{PrevStack:4} unless data storage asset:context {Stack:4} run function asset:effect/0233.flame_armor/fullset/dis_equip

# フルセット効果を付与
    execute unless data storage asset:context PreviousField{PrevStack:4} if data storage asset:context {Stack:4} run function asset:effect/0233.flame_armor/fullset/equip

# スタックを記録
    data modify storage asset:context this.PrevStack set from storage asset:context Stack
```

##### `fullset/equip.mcfunction` / `fullset/dis_equip.mcfunction`
セット成立時の追加効果はここに書く。`api:modifier/<対象>/add`で補正追加 → `dis_equip`で`remove`、 が定型パターン。

```mcfunction
#> asset:effect/0233.flame_armor/fullset/equip
# @within function asset:effect/0233.flame_armor/*given/

# 火攻撃
    data modify storage api: Argument.UUID set value [I;1,3,233,0]
    data modify storage api: Argument.Amount set value 0.02
    data modify storage api: Argument.Operation set value "multiply_base"
    function api:modifier/attack/fire/add

# 火耐性
    data modify storage api: Argument.UUID set value [I;1,3,233,0]
    data modify storage api: Argument.Amount set value 0.02
    data modify storage api: Argument.Operation set value "multiply_base"
    function api:modifier/defense/fire/add

# 演出
    particle flame ~ ~1.2 ~ 0.4 0.5 0.4 0 20 normal @a
    playsound minecraft:entity.blaze.shoot player @a ~ ~ ~ 1 0.2 0
```

```mcfunction
#> asset:effect/0233.flame_armor/fullset/dis_equip
# @within function
#   asset:effect/0233.flame_armor/re-given/
#   asset:effect/0233.flame_armor/remove/

# 火攻撃
    data modify storage api: Argument.UUID set value [I;1,3,233,0]
    function api:modifier/attack/fire/remove

# 火耐性
    data modify storage api: Argument.UUID set value [I;1,3,233,0]
    function api:modifier/defense/fire/remove
```

#### 既存のフルセット実装の例
* `flame_armor` (EffectID 233 / Artifact 624,625,626,627)
* `flame_devil_armor` (EffectID 246 / Artifact 1038,1039,1040,1041)
* `aurora_armor` (EffectID 244 / Artifact 787,788,789,790)

実装に迷ったらこれらを読むと参考になるよ。

### 6.3. Modifier の注意点
#### Operation の使い分け
| Operation | 計算式 | 用途 |
|---|---|---|
| `add` | ベース値 + Amount | 固定値加算 (例: 最大 HP+10) |
| `multiply_base` | ベース値 × (1 + Amount) | **倍率増減の基本**。 +10%は`0.1d` |
| `multiply` | 前段の結果 × (1 + Amount) | 多段重複の乗算。 Modifier が複数あると順番に適用 |

詳しい挙動は[Gamepedia](https://minecraft.fandom.com/wiki/Attribute#Operations)参照。

#### フルセット時の重複加算に注意
4 部位それぞれの`Equipment.Modifiers`は**重複加算される**よ。例えば全部位で`{Type:"defense/fire",Amount:0.1d,Operation:"multiply_base"}`を指定すると、フルセットで火耐性+40%が掛かる。

意図しない倍率になるのを避ける方法:
* 各部位で 1/4 ずつ書いて合計 100%にする (例: 0.025d を 4 部位で合計 0.1d 相当)
* `StackReduction`で減衰させる
* フルセット時のみ追加効果を出したい場合は、上記 6.2 の`fullset/equip`で`api:modifier/<Type>/add`を呼ぶ方式に統一する

## 7. 高度なトピック
ここから先は応用編。普通の神器を作る分には知らなくても困らないけど、込み入った神器を書こうとすると必要になってくるよ。

### 7.1. マルチトリガー神器の作り方
1 個の神器で複数のトリガー(例: 近接攻撃時とキル時の両方で効果を出す)を使いたい時は、**ディレクトリと関数 tag 登録を増やして**実現するよ。

#### 大事なこと
* `Trigger`フィールドは**Lore 表示用の主トリガーを 1 個書くだけ**。実際の挙動とは独立。
* 副トリガーは、`<神器名>/<副トリガー名>/{1.trigger,2.check_condition,3.main}.mcfunction`の 3 点セットを別ディレクトリに作って、対応する tag ファイル(`attack/melee.json`等)に登録する。
* 副トリガーで`common/use/<slot>`を呼ぶかどうかは設計者次第。主側で MP/CD を管理してるなら副側では呼ばずに、演出と効果だけ書くパターンが多いよ。

#### 例: 渇望の剣 (`0292.craving_sword`)
* `Trigger:"onAttackByMelee"` (主) - 近接攻撃時に物理ダメージ
* キル時の追加効果 (副) - 撃破時に HP 回復

##### ディレクトリ構成
```
asset/functions/artifact/0292.craving_sword/
    register.mcfunction
    give/
        1.trigger.mcfunction
        2.give.mcfunction         # Trigger:"onAttackByMelee" (主、表示用)
    melee/                         # 近接攻撃時の処理
        1.trigger.mcfunction       # → tags/.../attack/melee.json に登録
        2.check_condition.mcfunction
        3.main.mcfunction          # MP消費 + 物理ダメージ加算 + 演出
    kill/                          # キル時の処理 (副)
        1.trigger.mcfunction       # → tags/.../killed.json に登録
        2.check_condition.mcfunction
        3.main.mcfunction          # 副なのでMP/CDは消費しない、 HP回復のみ
```

##### 副トリガーの`1.trigger.mcfunction`
中身は主トリガーと全く同じパターン。ファイルパスだけが違う。
```mcfunction
#> asset:artifact/0292.craving_sword/kill/1.trigger
#
# @within tag/function asset:artifact/killed
    execute if data storage asset:context id{mainhand:292} run function asset:artifact/0292.craving_sword/kill/2.check_condition
```

##### 副トリガーの`3.main.mcfunction` (MP 消費なし ver)
```mcfunction
#> asset:artifact/0292.craving_sword/kill/3.main
#
# @within function asset:artifact/0292.craving_sword/kill/2.check_condition

# common/use/<slot> を呼ばない (主側でCD/MP消費済み)

# 演出
    particle minecraft:composter ~ ~1 ~ 0.5 0.5 0.5 1 20 force @s
    playsound minecraft:entity.arrow.hit_player player @s ~ ~ ~ 1 1

# HP回復
    data modify storage api: Argument.Heal set value 5f
    function api:heal/modifier
    function api:heal/
    function api:heal/reset
```

##### 関数 tag への登録
```json
// data/asset/tags/functions/artifact/attack/melee.json
{
    "values": [
        "asset:artifact/0292.craving_sword/melee/1.trigger"
    ]
}

// data/asset/tags/functions/artifact/killed.json
{
    "values": [
        "asset:artifact/0292.craving_sword/kill/1.trigger"
    ]
}
```

#### ディレクトリ名の付け方
* `trigger/` (1 個しかトリガーがない時のデフォルト)
* `melee/` `projectile/` `explosion/` (攻撃種別ごと)
* `kill/` (キル時)
* `equip/` `dis_equip/` (装備変化時)
* `tick/` (毎 tick)

読み手にわかりやすければ自由に命名して OK 。

### 7.2. トリガーで使えるタグ (Victim/Attacker/Healer/Receiver)
attack / damage / heal / receive_heal の各トリガーが発火している時、関連する Entity に自動でタグが付与されるよ。神器の処理中だけ存在する一時タグで、トリガー処理が終わったら自動で外される。

|     タグ     | 付与対象                                  | 付与条件                            | 距離制限 | 使えるトリガー                                                                                   |
| :----------: | :---------------------------------------- | :---------------------------------- | :------: | :----------------------------------------------------------------------------------------------- |
|   `Victim`   | `@e[type=#lib:living_without_player]`     | `MobUUID = Attack.To[i]`            |  ..150   | `attack/*` (melee/projectile/explosion 全種)                                                     |
|  `Attacker`  | `@e[type=#lib:living_without_player]`     | `MobUUID = Damage.From`             |  ..150   | `damage/*` (melee/drowning/projectile/explosion/fire/freezing/lightning/other + from_entity/*) |
|  `Receiver`  | `@a` (プレイヤーのみ)                     | `UserID = Heal.To[i]`               |  なし    | `heal`                                                                                           |
|   `Healer`   | `@a` (プレイヤーのみ)                     | `UserID = ReceiveHeal.From`         |  なし    | `receive_heal`                                                                                   |

#### 使い方
攻撃対象に追撃ダメージを与える例:
```mcfunction
#> asset:artifact/<name>/melee/3.main
    function asset:artifact/common/use/mainhand

# 攻撃したEntity (Victimタグ持ち) に追加ダメージ
    execute as @e[tag=Victim,distance=..8] at @s run function <追加ダメージfunction>
```

被弾時に攻撃元にカウンターする例:
```mcfunction
#> asset:artifact/<name>/damage/3.main
    function asset:artifact/common/use/<slot>

# 攻撃元 (Attackerタグ持ち) にカウンター
    execute as @e[tag=Attacker,distance=..150] at @s run function <カウンターfunction>
```

回復してくれたプレイヤーに感謝を返す例:
```mcfunction
#> asset:artifact/<name>/receive_heal/3.main
# 回復元 (Healerタグ持ち) にお返しのバフ
    execute as @a[tag=Healer] run function <バフ付与function>
```

#### 注意点
* `Victim` / `Attacker`は**プレイヤーには付かない** (`#lib:living_without_player`限定)。プレイヤー対プレイヤーの状況では使えない。
* `Receiver` / `Healer`は逆に**プレイヤーにしか付かない** (`@a`)。 Mob を回復しても Mob には付かないので、神器の効果として Mob を回復した場合、ターゲット側に付与する処理は自前で書く必要があるよ。
* 150m の距離制限がある (`Victim`/`Attacker`)。遠距離攻撃で遠くから飛んできた弾で被弾した場合、 150m 超だと Attacker タグが付かないことがある。

### 7.3. IsDoT / IsHoT のルール
継続ダメージ (DoT = Damage over Time) や継続回復 (HoT = Heal over Time) のたびに神器トリガーが発火すると、毒や燃焼で神器が連発されて困ったことになるよね。なので TSB にはこれを抑止する仕組みがあるよ。

#### 仕組み
`api:damage/`や`api:heal/`を呼ぶ前に`Argument.ApplyTrigger`を`false`にしておくと、そのダメージ/回復は**神器のトリガーを発火させない**継続効果として扱われる。

```mcfunction
# DoT扱いのダメージを与える側
    data modify storage api: Argument.Damage set value 2.0f
    data modify storage api: Argument.AttackType set value "Magic"
    data modify storage api: Argument.ApplyTrigger set value false   # ← これがDoTの宣言
    function api:damage/
    function api:damage/reset
```

これにより:
* `asset:context.Attack.IsDoT` (or `Damage.IsDoT`) が`true`にセットされる
* 神器側の`2.check_condition`で`IsDoT:true`を弾く処理が一般的

#### 神器側で除外する書き方
攻撃系の神器で「 DoT では発動したくない」場合は、`2.check_condition`にこの一行を入れておくと安心。

```mcfunction
#> asset:artifact/<name>/melee/2.check_condition
    function asset:artifact/common/check_condition/mainhand

# 通常チェックは通っても、DoTダメージのときはキャンセル
    execute if entity @s[tag=CanUsed] if data storage asset:context Attack{IsDoT:true} run tag @s remove CanUsed

    execute if entity @s[tag=CanUsed] run function asset:artifact/<name>/melee/3.main
```

HoT 側も同じ要領。`Heal{IsHoT:true}` / `ReceiveHeal{IsHoT:true}` で判定する。

#### 制作者が`ApplyTrigger:false`を指定する場面
* 自分の神器が DoT エフェクト(毒・出血・延焼など)を放つ時 → 継続ダメージで自身のトリガーを再帰発火させないため
* 治癒系の tick 内回復を作る時 → 毎 tick の回復で別の神器が連鎖発火しないように

エフェクト側 (例: `asset:effect/0307.bleeding/tick/damage`) では`ApplyTrigger:false`を指定して、神器側では DoT を弾く、というのが定型のペア。

#### Vanilla ダメージの扱い
バニラ由来のダメージ(火・毒・落下・奈落 等)は実装上 **すべて IsDoT:false 扱い** になってるよ。本来は毒は`true`にしたいけど判定が技術的に難しいので、現状全部`false`。  
→ つまり、神器側で`IsDoT`を見て弾く設計にすれば、自前で立てた DoT だけを除外できる。

## 8. Q & A
### Q. 神器が動かないんだけど:anger:
A. いろいろな理由があるけど、とりあえず game output を確認してみて

game output はランチャーの設定から`ゲーム開始時に出力ログを開く(en: Open output log when games start)`にチェックをつけることで確認できるよ。

エラーが出てたらそれの通りに従ってみてね。エラーが出てなかったり、エラーの意味が分からないときは質問用のチャンネルで聞いてみてね。

よくあるハマりポイントもまとめておくよ:
* **MP/CD が消費されない** → `3.main`の冒頭で`common/use/<slot>`を呼んでない可能性
* **常に発動できる/全然発動できない** → `1.trigger`で`id{<slot>:<id>}`の`<slot>`と`<id>`が`2.give`と一致してるか確認
* **Equipment.Modifiers が想定の 4 倍効いてる** → フルセットで全部位に同じ補正を書いた結果。 1/4 にするか、`fullset/equip`方式に変える ([Modifier の注意点](#63-modifier-の注意点)参照)
* **DoT で神器が連発される** → `2.check_condition`で`IsDoT:true`/`IsHoT:true`を弾く ([IsDoT / IsHoT のルール](#73-isdot-ishot-のルール)参照)
* **副トリガーの神器が誤発動する** → `1.trigger`の`id{<slot>:<id>}`が正しいか、副トリガー用の`2.check_condition`で`DisabledCheckFlag`を意図通りに設定しているか

### Q. GitEmoji の使い方わからない><
A. PullRequest を master に merge するときにこっちでつけるから使わなくても大丈夫。

### Q. この音だけ Playsound で鳴らないんだけど？
A. 一部の SoundEvent はリソースパックで無効化されています。  
代わりに音源ファイルを指定できるようになっているので、そちらに置き換えてください。 (装備音は variant が複数あって、 リソパ側で 1 〜 N の中からランダム選択される)

|     無効化されている SoundEvent      | 置き換え先                                                    |
| :----------------------------------- | :------------------------------------------------------------ |
| minecraft:entity.player.levelup      | ogg:random.levelup                                            |
| minecraft:item.armor.equip_chain     | ogg:item.armor.equip_chain1 〜 equip_chain6 (ランダム)        |
| minecraft:item.armor.equip_diamond   | ogg:item.armor.equip_diamond1 〜 equip_diamond6 (ランダム)    |
| minecraft:item.armor.equip_elytra    | ogg:item.armor.equip_leather1 〜 equip_leather6 (※leather と共通) |
| minecraft:item.armor.equip_gold      | ogg:item.armor.equip_gold1 〜 equip_gold6 (ランダム)          |
| minecraft:item.armor.equip_iron      | ogg:item.armor.equip_iron1 〜 equip_iron6 (ランダム)          |
| minecraft:item.armor.equip_leather   | ogg:item.armor.equip_leather1 〜 equip_leather6 (ランダム)    |
| minecraft:item.armor.equip_netherite | ogg:item.armor.equip_netherite1 〜 equip_netherite4 (ピッチ違い含む計 8 variant) |
| minecraft:item.armor.equip_turtle    | ogg:mob.turtle.armor (ピッチ違い計 3 variant)                 |

### Q. 情報が足りないんだけど:anger:
A. いや本当にごめんなさい。足りない部分教えてくれたら優先して記述します。
