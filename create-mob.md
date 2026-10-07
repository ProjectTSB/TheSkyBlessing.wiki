- [1. 事前に済ませてね](#1-事前に済ませてね)
- [2. テンプレートを作成する](#2-テンプレートを作成する)
- [3. MOBのステータスの設定](#3-mobのステータスの設定)
    - [未設定にした場合の初期値](#未設定にした場合の初期値)
    - [Typeについて](#typeについて)
- [4. MOBの処理を記載する](#4-mobの処理を記載する)
  - [4.1. 各トリガーに関する詳細な情報](#41-各トリガーに関する詳細な情報)
    - [Tick (~/tick/*.mcf)](#tick-tickmcf)
    - [Attack (~/attack/*.mcf)](#attack-attackmcf)
    - [Hurt (~/hurt/*.mcf)](#hurt-hurtmcf)
    - [Death (~/death/*.mcf)](#death-deathmcf)
    - [Rejoin (~/rejoin_process.mcf)](#rejoin-rejoin_processmcf)
- [5. 基本的な情報](#5-基本的な情報)
  - [テスト方法](#テスト方法)
  - [対象に～する](#対象にする)
  - [いろいろ作りたくない！ coreになんかないの？](#いろいろ作りたくない-coreになんかないの)
  - [汎用能力タグについて](#汎用能力タグについて)
  - [AttributeのUUIDの形式](#attributeのuuidの形式)
- [6. Q & A](#6-q-a)
  - [Q. MOBがうまく動かないんだけど](#q-mobがうまく動かないんだけど)
  - [Q. GitEmojiの使い方わからない](#q-gitemojiの使い方わからない)
  - [Q. この音だけPlaysoundで鳴らないんだけど？](#q-この音だけplaysoundで鳴らないんだけど)
  - [Q. 情報が足りないんだけど](#q-情報が足りないんだけど)

## 1. 事前に済ませてね
* [TSBリポジトリのクローン, ブランチを切っている状態](How-to-use-Git)
* 推奨拡張機能の導入
* スプレッドシートに記入

## 2. テンプレートを作成する
まずは[MC Datapack Utility](https://marketplace.visualstudio.com/items?itemName=ChenCMD.mc-datapack-utility)を利用してMOBアセットのテンプレートを作成するよ。  
`Datapack: Create Datapack template`を実行してね。デフォルトだと`Shift + Alt + D -> Shift + Alt + T`を押すと動作するよ。

すると下記の画像みたいなメニューが出てくるから`データパックにテンプレートを追加する`を選択してね。

![image](https://user-images.githubusercontent.com/46134240/100603659-c3c40f00-3348-11eb-9c6b-a190e83f1dc1.png)

出てきたダイアログでデータパックを選択できるから`Asset`フォルダを指定するよ。

次にテンプレートを生成する名前空間を選択できるから下記の命名規則に沿って名前を入力してね。

> #### MOB名の命名規則
> * `<四桁のID>.<MOB名(snake_case)>`で名前を記述してね。0パディングするよ
> * MOB名は基本的に英語に翻訳したものを使うよ (英語が出来ない場合は[Google翻訳](https://translate.google.co.jp/?hl=ja&tab=wT)や[みらい翻訳](https://miraitranslate.com/trial), [DeepL](https://www.deepl.com/ja/translator)とか使ってみてね)
> * 各単語を`_`区切ってね
> * 英語に翻訳できないような物はローマ字にしてね
>
>   ローマ字にしたときに表記ゆれがあるような物は[ヘボン式](https://www.ezairyu.mofa.go.jp/passport/hebon.html)に従ってね

MOB名を入力すると生成するテンプレートを選ぶメニューが出るから、MOBに合わせたトリガーにチェックを付けて`OK`を押してね。

![image](https://user-images.githubusercontent.com/61045441/141456783-82266e9d-5395-4911-ac14-0ee355c0e3bf.png)

そしたら、IDと元となるMOBのID(entity_type)を聞かれると思うから入力してね。

これでテンプレートが`Asset/data/asset/functions/mob/<MOB名>/~`に生成されてるはずだよ。


## 3. MOBのステータスの設定
> 注: ここから先基本的にfunction名は下記のような省略した形で記載するよ
>
> `Asset/data/asset/functions/mob/<MOB名>/summon/1.trigger.mcfunction` -> `~/summon/1.trigger.mcf`

生成されたテンプレートの中に`~/summon/2.summon.mcf`ってfunctionがあるはずだよ。多分画像みたいになってるはずなんだけど。

![image](https://user-images.githubusercontent.com/61045441/141512706-65c2b163-9b2f-4f4e-8edf-c3227124d242.png)

下記の説明を読みながら9~55行の`… set value ～`の部分を記載してね

|      設定名       | 必須  |     設定する型      | 説明                                                                                          | 例                                                                                    |
| :---------------: | :---: | :-----------------: | :-------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------          |
|        ID         |   o   |         int         | MOBのID<br>スプレッドシートのID欄の物をそのまま入れてね                                       | `… value 1`                                                                           |
|       Type        |   o   |       string        | MOBの種別<br>記述は[Typeについて](#typeについて)を参照                                        | `… value "Enemy"`                                                                     |
|   Interferable    |   o   |       boolean       | そのMOBに神器等で干渉できるか否か                                                             | `… value true`                                                                        |
|       Name        |   x   | TextComponentString | MOBの名前                                                                                     | `… value '{"text":"MOB名","color":"red"}'`                                            |
|  Weapon.Mainhand  |   x   |        Item         | MOBがメインハンドに持つアイテム                                                               | `… value {id:"minecraft:stick",Count:1b,tag:{Enchantments:[{id:"sharpness",lvl:5}]}}` |
|  Weapon.Offhand   |   x   |        Item         | MOBがオフハンドに持つアイテム                                                                 | `… value {id:"minecraft:shield",Count:1b}`                                            |
| WeaponDropChances |   x   |       Float[]       | MOBが持つアイテムのドロップ率                                                                 | `… value [1.0f,0.75f]`                                                                |
|    Armor.Head     |   x   |        Item         | MOBが頭に装備するアイテム                                                                     | `… value {id:"minecraft:glass",Count:1b}`                                             |
|    Armor.Chest    |   x   |        Item         | MOBが胴に装備するアイテム                                                                     | `… value {id:"minecraft:iron_chestplate",Count:1b}`                                   |
|    Armor.Legs     |   x   |        Item         | MOBが脚に装備するアイテム                                                                     | `… value {id:"minecraft:golden_leggings",Count:1b}`                                   |
|    Armor.Feet     |   x   |        Item         | MOBが足に装備するアイテム                                                                     | `… value {id:"minecraft:golden_boots",Count:1b}`                                      |
| ArmorDropChances  |   x   |       Float[]       | MOBが装備するアイテムのドロップ率                                                             | `… value [0.0f,0.0f,0.1f,0.15f]`                                                      |
|      Health       |   x   |       double        | MOBの体力                                                                                     | `… value 50.0`                                                                        |
|   AttackDamage    |   x   |       double        | MOBの攻撃力                                                                                   | `… value 5.0`                                                                         |
|      Defense      |   x   |       double        | MOBの防御力<br>大ダメージの場合0.8%/1pt<br>小ダメージの場合約4%/1ptカット<br>30ptを上限とする | `… value 12.0`                                                                        |
|  SpecialDefense   |   x   |       double        | MOBの防具強度力<br>1ptにつきダメージを大きく減らす<br>20ptを上限とする                        | `… value 4.0`                                                                         |
|       Speed       |   x   |       double        | MOBの移動速度                                                                                 | `… value 2.3`                                                                         |
|    FollowRange    |   x   |       double        | MOBの探知範囲                                                                                 | `… value 25.0`                                                                        |
|  KnockBackResist  |   x   |       double        | MOBのノックバック耐性                                                                         | `… value 0.5`                                                                         |
|  Resist.Physical  |   x   |       double        | MOBの物理属性倍率<br>防御,特殊防御力での軽減計算前に補正 1.0 = 100%                           | `… value 0.9`                                                                         |
|   Resist.Magic    |   x   |       double        | MOBの魔法属性倍率<br>防御,特殊防御力での軽減計算前に補正 1.0 = 100%                           | `… value 0.8`                                                                         |
|    Resist.Fire    |   x   |       double        | MOBの火属性倍率<br>防御,特殊防御力での軽減計算前に補正 1.0 = 100%                             | `… value 0.8`                                                                         |
|   Resist.Water    |   x   |       double        | MOBの水属性倍率<br>防御,特殊防御力での軽減計算前に補正 1.0 = 100%                             | `… value 0.85`                                                                        |
|  Resist.Thunder   |   x   |       double        | MOBの雷属性倍率<br>防御,特殊防御力での軽減計算前に補正 1.0 = 100%                             | `… value 0.4`                                                                         |

#### 未設定にした場合の初期値
|        設定        |       初期値        |
| :----------------: | :-----------------: |
| 所持/装備アイテム  |      何も無し       |
|     ドロップ率     |     全て0f(0%)      |
| 属性倍率(Resist.*) |    全て1f(100%)     |
|       その他       | 元となるMOBそのまま |

#### Typeについて
IDは下記のもののみが使えるよ。それぞれの意味は[ここ](tags)見てね
* Friend
* Enemy
* Enemy.Boss
* Projectile
* Npc
* Object



## 4. MOBの処理を記載する
MOBのステータスを記載したら、最後にそのMOBがそのトリガー時にする処理を記載するよ。  
具体的には、各トリガーの`~/<トリガー名>/2.<トリガー名>.mcf`に処理を記載してね。

### 4.1. 各トリガーに関する詳細な情報

#### Tick (~/tick/*.mcf)
とくにないよ

#### Attack (~/attack/*.mcf)
攻撃先のプレイヤーにタグ: `Victim`が付与されているよ。

#### Hurt (~/hurt/*.mcf)
ダメージの要因となったプレイヤーにタグ: `Attacker`が付与されているよ。  
このトリガーは`lib:damage/`を利用した攻撃、もしくはバニラの攻撃手段でしかトリガーされないよ

#### Death (~/death/*.mcf)
死ぬ原因となったプレイヤーがいた場合、そのプレイヤーにタグ: `Killer`が付与されているよ。  
また、このトリガーでは実行元が判別用のアイテムになっているので使用できないよ。  
MOB等についてるスコアとかも参照できないので気をつけてね。

#### Rejoin (~/rejoin_process.mcf)
プレイヤーが再Joinした時にトリガーされるよ。  
使用用途や使い方は[ここ](RejoinRule)見てね。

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

* #lib:livingに含まれているあらゆるMobにはMobUUIDのスコアが付与されています。(Playerを除く)  
  読み取りに限りペアリング等自由に使用可能ですが、別のEntity等にスコアをコピーする際はMobUUID以外のobjectをコピー先に指定してください。

### テスト方法
ワールドに入って`function asset:mob/<MOB名>/summon/2.summon`を実行してね。

### 対象に～する
[API](api)のページを参照してね。

### いろいろ作りたくない！ coreになんかないの？
[Libraries](libraries)のページを参照してみてね。無かったらちぇんにメンション飛ばしてくれたら実装するかも。

### 汎用能力タグについて
MobAssetのMobはいくつかの汎用能力タグを利用できます。  
利用可能なタグ:
* `AutoKillWhenDieVehicle`
  PassengersのEntityに付与することで、下のEntityが死亡した際に自動的にキルされます。
* `AlwaysInvisible`
  常に透明化エフェクトが付与されます。何らかの要因でeffectがclearされても次のtickで再び付与されます。
* `AlwaysSlowFall`
  常に落下速度低下エフェクトが付与されます。何らかの要因でeffectがclearされても次のtickで再び付与されます。
* `AntiBurn`
  炎上に耐性を持ちます。このタグが付いている間、炎上しても次のtickで消化されます。
* `AlwaysBurn`
  常に炎上します。入水や雨などで消化されても次のtickで再び炎上します。
* `AntiFallDamage`
  落下ダメージに完全な耐性を持ちます。
* `AntiVoid`
  奈落への落下に完全な耐性を持ちます。奈落に落ちた場合、最も近いプレイヤーの下に円状のparticleを出し、そこへ数秒後にワープします。  
  その際、一定範囲内のプレイヤーに最大体力に応じた割合ダメージを与えます。
* `Drown`
  ゾンビ、ハスク限定のtagで、水没によってmobの種類が変化するようになります。
* `Frozen`
  スケルトン限定のtagで、粉雪に浸かることによってmobの種類が変化するようになります。

### AttributeのUUIDの形式
UUID:[I;1,2,MOBID,任意]の形式で書いてね

また、/attributeを使う場合は上記のUUIDを16進数になおしてね

例: `00000001-0000-0002-0000-000500000000`

16進数にする方法は[Minecraft UUID Converter](https://www.soltoder.com/mc-uuid-converter/)を使えばいいよ

## 6. Q & A
### Q. MOBがうまく動かないんだけど
A. いろいろな理由があるけど、とりあえずgame outputを確認してみて

game outputはランチャーの設定から`ゲーム開始時に出力ログを開く(en: Open output log when games start)`にチェックをつけることで確認できるよ。

エラーが出てたらそれの通りに従ってみてね。エラーが出てなかったり、エラーの意味が分からないときはちぇんにメンション飛ばして聞いてみてね。

### Q. GitEmojiの使い方わからない
A. PullRequestをmasterにmergeするときにこっちでつけるから使わなくても大丈夫。

### Q. この音だけplaysoundで鳴らないんだけど？
A. 自動で鳴ってしまう一部のサウンドはリソースパックで無効化しています。  
playsoundで使う場合は`minecraft:`を`disabled_sounds:`に置き換えてください。

|     無効化されている SoundEvent      |
| :----------------------------------- |
| minecraft:entity.player.levelup      |
| minecraft:item.armor.equip_chain     |
| minecraft:item.armor.equip_diamond   |
| minecraft:item.armor.equip_elytra    |
| minecraft:item.armor.equip_gold      |
| minecraft:item.armor.equip_iron      |
| minecraft:item.armor.equip_leather   |
| minecraft:item.armor.equip_netherite |
| minecraft:item.armor.equip_turtle    |

### Q. 情報が足りないんだけど
A. いや本当にごめんなさい。足りない部分教えてくれたら優先して記述します。