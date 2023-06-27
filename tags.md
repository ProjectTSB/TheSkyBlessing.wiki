- [Friend](#friend)
- [Enemy](#enemy)
  - [Enemy.Boss](#enemyboss)
- [Projectile](#projectile)
- [Npc](#npc)
- [Object](#object)
- [Death](#death)
- [Uninterferable](#uninterferable)
- [PlayerShouldInvulnerable](#playershouldinvulnerable)


## Friend
プレイヤーを含む味方Entityに付与されるtagです。


## Enemy
敵対Entityに付与されるtagです。


### Enemy.Boss
敵対Entityの中でも強力な敵対存在に付与されるtagです。

#### 必須タグ
* [Enemy](#Enemy)


## Projectile
飛翔体等のEntityに付与されるtagです。

#### 必須タグ
* [Friend](#Friend) / [Enemy](#Enemy)

## Npc
村人等のEntityに付与されるtagです。


## Object
装飾等のEntityに付与されるtagです。


## Death
死亡中のプレイヤーに付与されるtagです。


## Uninterferable
干渉不能なEntityに付与されるtagです。


## PlayerShouldInvulnerable
クリエイティブモード、またはスペクテイターモードになっているプレイヤーに付与されるtagです。


## AutoKillWhenDieVehicle
このtagの付与者は、乗っているエンティティが消滅した場合、自動で消滅するようになります。

## AllowProcessingCommonTag
このTagの付与者は、上記タグの効果が発揮されるようになります。逆に言えば、AssetMobでないものは、上記のタグをつけても効果がありません。
このTagはAssetMobではないものに付与することが想定されています。