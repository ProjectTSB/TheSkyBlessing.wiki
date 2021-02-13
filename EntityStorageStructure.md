# EntityStorageの構造について
```
root : entity
└ MobData : Compound
  ├ PhysicalDEF : int
  ├ MagicDEF : int
  ├ FireDEF : int
  ├ WaterDEF : int
  └ ThunderDEF : int

root : player
├ Name : String
├ LostItems : Item[]
└ SneakData : Compound
  ├ mainhand : Item
  ├ offhand : Item
  ├ head : Item
  ├ chest : Item
  ├ legs : Item
  └ feet : Item
```
> note:
> * ここでは通称としてEntityStorageと呼んでいるが、正式名称はOhMyDatである。
> * ここに記載されている情報は`dev/chen`ブランチを主として記載しているため、`master`ブランチとは差異がある場合があります。