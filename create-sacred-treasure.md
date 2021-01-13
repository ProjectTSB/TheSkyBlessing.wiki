# 神器の作り方

1. [事前に済ませてね](#事前に済ませてね)
1. [テンプレートを作成する](#テンプレートを作成する)
    * [神器名の命名規則](#神器名の命名規則)
1. [神器の基本情報の設定](#神器の基本情報の設定)
    * [トリガーのリスト](#トリガーのリスト)
    * [信仰のリスト](#信仰のリスト)
    * [消費アイテムに関する説明の形式](#消費アイテムに関する説明の形式)
1. [神器の処理の記述](#神器の処理の記述)
    * [トリガーのイベントを受け取る](#トリガーのイベントを受け取る)
        * [SlotIDについて](#SlotIDについて)
        * [slot: autoについて](#slot-autoについて)
    * [発動条件をチェックする](#発動条件をチェックする)
    * [神器の効果を作る](#神器の効果を作る)
        * [基本的な情報](#基本的な情報)
        * [対象にダメージを与える](#対象にダメージを与える)
        * [対象を回復する](#対象を回復する)
1. [Q & A](#q--a)
    * [Q. 神器が動かないんだけど:anger:](#q-神器が動かないんだけどanger)
    * [Q. 情報が足りないんだけど:anger:](#q-情報が足りないんだけどanger)

## 事前に済ませてね
* [TSBリポジトリのクローン, ブランチを切っている状態](How-to-use-Git)
* 推奨拡張機能の導入

## テンプレートを作成する
まずは[MCDatapackUtility](https://marketplace.visualstudio.com/items?itemName=ChenCMD.mc-datapack-utility)を利用して神器アセットのテンプレートを作成します。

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
>   ローマ字にしたときに表記ゆれがあるような物は[ヘボン式](https://www.ezairyu.mofa.go.jp/passport/hebon.html)に従ってね

神器名を入力すると生成するテンプレートを選ぶメニューが出るから、神器に合わせたトリガーにチェックを付けて`OK`を押してね。

![image](https://user-images.githubusercontent.com/46134240/100609016-abf08900-3350-11eb-824e-6d15a3d20237.png)

これでテンプレートが`Asset/data/asset/functions/sacred_treasure/<神器名>/~`に生成されてるはずだよ。

## 神器の基本情報の設定
> 注: ここから先基本的にfunction名は下記のような省略した形で記載するよ
>
> `Asset/data/asset/functions/sacred_treasure/<神器名>/_.give.mcfunction` -> `~/_.give.mcf`

生成されたテンプレートの中に`~/_.give.mcf`ってfunctionがあるはずだよ。多分画像みたいになってるはずなんだけど。

![image](https://user-images.githubusercontent.com/46134240/103298845-85506b80-4a3e-11eb-993c-c36650dc65b2.png)

下記の説明を読みながら11~30行の`… set value ～`の部分を記載してね

|設定名          |必須|設定する型              |説明                                                      |例                                                                     |
|:--------------:|:--:|:----------------------:|:-------------------------------------------------------- |:--------------------------------------------------------------------- |
| ID             | ✓ | Int                    | 神器のID<br>スプレッドシートのID欄の物をそのまま入れてね | `… value 1`                                                          |
| Item           | ✓ | ItemID                 | 元となるアイテムのID                                     | `… value "minecraft:glass"`                                          |
| Name           | ✓ | TextComponent          | 神器の名前<br>defaultでitalicは設定されるよ              | `… value '{"text":"神器名","color":"green"}'`                        |
| Lore           | ✓ | TextComponent[]        | 神器の説明文<br>defaultでitalicとcolorは設定されるよ     | `… value ['{"text":"1行目"}','{"text":"2行目"}']`                    |
| CostText       |    | TextComponent          | 消費アイテムに関する説明<br>表記については下記参照       | `… value '[{"translate":"item.minecraft.gunpower"},{"text":" x3"}]'` |
| RemainingCount | ✓ | Int                    | 使用回数<br>ここに書いた回数がそのまま使える回数だよ     | `… value 5`                                                          |
| Trigger        | ✓ | String(下記参照)       | 発動するトリガー<br>記述はトリガーのリスト参照           | `… value "onClick"`                                                  |
| MPCost         | ✓ | Int                    | MP消費量                                                 | `… value 10`                                                         |
| MPRequire      |    | Int                    | MP必要量<br>設定しなかった場合消費量と同じになるよ       | `… value 50`                                                         |
| CanUsedGod     | ✓ | String\[\]\(下記参照\) | 使用することのできる信仰<br>記述は信仰のリスト参照       | `… value ["Flora","Nyaptov","Wi-ki"]`                                |
| CustomNBT      |    | NBTCompound            | 追加でアイテムに指定したいNBT<br>エンチャント等に使うよ  | `… value {tag:{Enchantments:[{id:"sharpness",lvl:1s}]}}`             |

> #### トリガーのリスト
> |ID        |トリガー    |
> |:--------:|:---------- |
> | onClick  | 右クリック |
> | shot     | 発射       |
> | itemUse  | 使用       |
> | passive  | パッシブ   |
> | onAttack | 攻撃       |
> | onDamage | 被ダメージ |
> | sneak    | スニーク   |

> #### 信仰のリスト
> |ID       |神          |
> |:-------:|:---------- |
> | Flora   | フローラ   |
> | Urban   | ウルバン   |
> | Nyaptov | ニャプトフ |
> | Wi-ki   | ウィ=キ    |
> | Rumor   | ルーモア   |

> #### 消費アイテムに関する説明の形式
> `アイテム x個数`の形式で書いてね
>
> 要求するアイテムがバニラアイテムの場合、translateを使って記載してね
>
> アイテム: `{"translate":"item.minecraft.<itemID>"}`
>
> ブロック: `{"translate":"block.minecraft.<itemID>"}`
>
> 例: `'[{"translate":"item.minecraft.gunpower"},{"text":" x3"}]'`

## 神器の処理の記述
### トリガーのイベントを受け取る
テンプレートでトリガーを指定したと思うんだけど実はそれだけじゃまだ動かないんだよね。

このfunctionはそのトリガーを発動する神器がなんであれ実行されるから、そこから自分の神器の処理だけを次の処理に渡すよ。

だからトリガーイベントを受け取って処理する部分を作るよ。

テンプレートの中に`~/1.trigger.mcf`ってfunctionがあるはずだよ。多分画像みたいになってるはずなんだけど。

![image](https://user-images.githubusercontent.com/46134240/102341431-2d941800-3fdb-11eb-8093-487bd46e7a25.png)

このファイルが呼び出された時にstorage: `asset:id`にプレイヤーの各装備のIDが入ってるからそれをチェックして、`~/2.check_condition.mcf`を実行してね。

そのためにこのファイルの8行目、`{<slot>:<id>}`を以下の形式で書き換えてね。

slot: slotIDを記入してね

id: `~/_.give.mcf`の12行目で定義した神器ID

> #### SlotIDについて
> 他の場所でも使われるけどIDはこの6つのみだよ
> | ID       | 対応する場所 |
> |:--------:|:------------:|
> | mainhand | メインハンド |
> | offhand  | オフハンド   |
> | feet     | 足防具       |
> | legs     | 脚防具       |
> | chest    | 胸防具       |
> | head     | 頭防具       |
> | auto     | 自動判定     |
>
> #### slot: autoについて
> autoは一部のトリガーの時、神器のスロットを自動で判別してくれるよ (例えば食べ物とか人参棒とか...)
>
> autoを使えるのはこのトリガーの一覧の物だけだよ これ以外のトリガーで使うとエラーを出力するから安心だね。
> * 人参棒クリック
> * 飲食

### 発動条件をチェックする
テンプレートの中に`~/2.check_condition.mcf`ってfunctionがあるはずだよ。多分画像みたいになってるはずなんだけど。

![image](https://user-images.githubusercontent.com/46134240/102341504-469cc900-3fdb-11eb-9d8f-b24b84f06f6c.png)

このfunctionでMPを持ってるかとかアイテムを持ってるかとかそもそも信仰があってるかとかを検査するよ。

8行目の最後にslotIDを記入してね

ここのファイルはアイテムを要求したりとか、特定の条件がないならslot以外記入する必要がないよ。

書く場合は10行目からの部分に書いてね。発動条件が満たされてない場合はCanUsedタグをremoveするように処理するといいよ。

### 神器の効果を作る
テンプレートの中に`~/3.main.mcf`ってfunctionがあるはずだよ。多分画像みたいになってるはずなんだけど。

![image](https://user-images.githubusercontent.com/46134240/102341559-59af9900-3fdb-11eb-9bcf-c925255faaba.png)

8行目の最後にslotIDを記入してね

このfunctionに神器の効果を書いていくよ。まぁ、コメントの通りだね。

#### 基本的な情報
* [コーディング規則](convetion)にしたがってね

* 一時的にスコアを扱いたいときはobjective: `Temporary`を使ってね。

  ※最後にresetを必ずしてね

<!-- * tickを跨ぐスコアを使いたい場合は -->

* 一時的にstorageを扱いたいときはstorage: `asset:temp`を使ってね。

  衝突防止のために神器IDを最初のcompoundを使ってね(e.g. `data get storage asset:temp <神器ID>.foo.bar`)

  ※これも最後にremoveを必ずしてね

* 何らかの要因でforceloadチャンクを利用したい場合、10000 2 10000 ~ 10016 255 10016の範囲を使ってね。

  10000 0(1) 10000にはシャルカーボックスがあるので注意。

* -1 -1 ~ 0 0はロードされてるけど描画に影響する物には使わないでね

#### テスト方法
1. ワールドに入って`function asset:sacred_treasure/<神器名>/_.give`を実行してね。

1. `function player_manager:believe/<対応する神の名前>`を実行して対応する神への信仰を得てね。

  その他の方法: `lib:debug/debug_privilege/`を実行してね。MPと信仰を無視して神器が使えるよ。

1. 本来の方法で神器を使ってね。

#### 対象に～する
[API](api)のページを参照してね。

#### いろいろ作りたくない！ coreになんかないの？
[Libraries](libraries)のページを参照してみてね。無かったらちぇんにメンション飛ばしてくれたら実装するかも。

## Q & A
### Q. 神器が動かないんだけど:anger:
A. いろいろな理由があるけど、とりあえずgame outputを確認してみて

game outputはランチャーの設定から`ゲーム開始時に出力ログを開く(en: Open output log when games start)`にチェックをつけることで確認できるよ。

エラーが出てたらそれの通りに従ってみてね。エラーの意味が分からないときはちぇんにメンション飛ばして聞いてみてね。

### Q. GitEmojiの使い方わからない><
A. PullRequestをmasterにmergeするときにこっちでつけるから使わなくても大丈夫。

### Q. 情報が足りないんだけど:anger:
A. いや本当にごめんなさい。足りない部分教えてくれたら優先して記述します。