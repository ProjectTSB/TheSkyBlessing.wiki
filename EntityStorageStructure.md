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
└ Items : Compound
  ├ SelectedItem : Item
  └ Inventory : Item[]
```
> note: ここでは通称としてEntityStorageと呼んでいるが、正式名称はOhMyDatである。