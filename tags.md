- [恒常タグ (Entityの分類)](#恒常タグ-entity-の分類)
  - [Friend](#friend)
  - [Enemy](#enemy)
    - [Enemy.Boss](#enemyboss)
  - [Projectile](#projectile)
  - [Npc](#npc)
  - [Object](#object)
  - [Death](#death)
  - [Uninterferable](#uninterferable)
  - [PlayerShouldInvulnerable](#playershouldinvulnerable)
- [汎用能力タグ (Mob専用)](#汎用能力タグ-mob-専用)
  - [AutoKillWhenDieVehicle](#autokillwhendievehicle)
  - [AllowProcessingCommonTag](#allowprocessingcommontag)
- [神器トリガー中の一時タグ](#神器トリガー中の一時タグ)
  - [Victim](#victim)
  - [Attacker](#attacker)
  - [Healer](#healer)
  - [Receiver](#receiver)

## 恒常タグ (Entity の分類)
ワールドに居続ける Entity に付与される分類用タグ。`@e[tag=Enemy]`のような形で selector に使うことが多いよ。

### Friend
プレイヤーを含む味方 Entity に付与される tag です。


### Enemy
敵対 Entity に付与される tag です。


#### Enemy.Boss
敵対 Entity の中でも強力な敵対存在に付与される tag です。

##### 必須タグ
* [Enemy](#enemy)


### Projectile
飛翔体等の Entity に付与される tag です。

#### 必須タグ
* [Friend](#friend) / [Enemy](#enemy)

### Npc
村人等の Entity に付与される tag です。


### Object
装飾等の Entity に付与される tag です。


### Death
死亡中のプレイヤーに付与される tag です。


### Uninterferable
干渉不能な Entity に付与される tag です。


### PlayerShouldInvulnerable
クリエイティブモード、またはスペクテイターモードになっているプレイヤーに付与される tag です。


## 汎用能力タグ (Mob 専用)
MobAsset の Mob に付与することで自動的に効果を発揮する tag 。 AssetMob 以外に付与したい場合は[AllowProcessingCommonTag](#allowprocessingcommontag)も必要だよ。

その他の tag(`AlwaysInvisible`, `AlwaysSlowFall`, `AntiBurn`, `AlwaysBurn`, `AntiFallDamage`, `AntiVoid`, `Drown`, `Frozen` 等)は[Mobの作り方](create-mob#汎用能力タグについて)を参照。

### AutoKillWhenDieVehicle
この tag の付与者は、乗っているエンティティが消滅した場合、自動で消滅するようになります。

### AllowProcessingCommonTag
この Tag の付与者は、上記タグの効果が発揮されるようになります。逆に言えば、 AssetMob でないものは、上記のタグをつけても効果がありません。
この Tag は AssetMob ではないものに付与することが想定されています。


## 神器トリガー中の一時タグ
神器の特定のトリガーが発火している間だけ、関連する Entity に自動で付与される一時 tag だよ。神器の処理が終わったら自動で外されるから、 tag 付与・解除を自前で書く必要はない。

詳しい使い方や注意点は[神器の作り方 - トリガーで使えるタグ](create-artifact#72-トリガーで使えるタグ-victimattackerhealerreceiver)を見てね。

### Victim
**プレイヤーが攻撃した Mob**に付与される tag 。

* 付与対象: `@e[type=#lib:living_without_player]` (プレイヤー以外の Living Mob)
* 付与条件: その攻撃の対象に含まれている Mob
* 距離制限: ..150
* 使えるトリガー: `attack/*` (melee/projectile/explosion 全種)

### Attacker
**プレイヤーを攻撃した Mob**に付与される tag 。

* 付与対象: `@e[type=#lib:living_without_player]`
* 付与条件: その被ダメージの発生元の Mob
* 距離制限: ..150
* 使えるトリガー: `damage/*` (melee/drowning/projectile/explosion/fire/freezing/lightning/other + from_entity/*)

### Healer
**プレイヤーを回復させた別のプレイヤー**に付与される tag 。

* 付与対象: `@a` (プレイヤーのみ)
* 付与条件: その回復の発生元のプレイヤー
* 距離制限: なし
* 使えるトリガー: `receive_heal`

### Receiver
**プレイヤーが回復させた別のプレイヤー**に付与される tag 。

* 付与対象: `@a` (プレイヤーのみ)
* 付与条件: その回復の対象に含まれているプレイヤー
* 距離制限: なし
* 使えるトリガー: `heal`
