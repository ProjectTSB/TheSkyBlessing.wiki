# EntityStorageの構造について
```
root : entity
└ MobData : Compound
  └ DEF : Compound
    ├ Physical : int
    ├ Magic : int
    ├ Fire : int
    ├ Water : int
    └ Thunder : int

root : player
├ Name : String
├ LostItems : Item[]
├ Modifiers : Compound
│ ├ Heal : float
│ ├ Damage : float
│ ├ AttackType : Compound
│ │ ├ Physical : float
│ │ └ Magic : float
│ │
│ └ ElementType : Compound
│   ├ None : float
│   ├ Fire : float
│   ├ Water : float
│   └ Thunder : float
│
├ ContextStash : Compound
│ ├ id : Compound
│ │ ├ auto : int
│ │ ├ mainhand : int
│ │ ├ offhand : int
│ │ ├ head : int
│ │ ├ chest : int
│ │ ├ legs : int
│ │ └ feet : int
│ │
│ ├ Items : Compound
│ │ ├ AutoSlot : string('auto' | 'mainhand' | 'offhand' | 'head' | 'chest' | 'legs' | 'feet')
│ │ ├ mainhand : Item
│ │ ├ offhand : Item
│ │ ├ head : Item
│ │ ├ chest : Item
│ │ ├ legs : Item
│ │ └ feet : Item
│ │
│ └ Inventory : Readonly Item[]
│
└ DataCache
  ├ abilities : ?
  ├ AbsorptionAmount : ?
  ├ ActiveEffects : ?
  ├ Air : ?
  ├ Attributes : ?
  ├ Brain : ?
  ├ CustomName : ?
  ├ CustomNameVisible : ?
  ├ DataVersion : ?
  ├ DeathTime : ?
  ├ Dimension : ?
  ├ EnderItems : ?
  ├ enteredNetherPosition : ?
  ├ FallDistance : ?
  ├ FallFlying : ?
  ├ Fire : ?
  ├ foodExhaustionLevel : ?
  ├ foodLevel : ?
  ├ foodSaturationLevel : ?
  ├ foodTickTimer : ?
  ├ Glowing : ?
  ├ Health : ?
  ├ HurtTime : ?
  ├ id : ?
  ├ Inventory : ?
  ├ Invulnerable : ?
  ├ Motion : ?
  ├ NoAI : ?
  ├ NoGravity : ?
  ├ OnGround : ?
  ├ Passengers : ?
  ├ playerGameType : ?
  ├ PortalCooldown : ?
  ├ Pos : ?
  ├ previousPlayerGameType : ?
  ├ recipeBook : ?
  ├ RootVehicle : ?
  ├ Rotation : ?
  ├ Score : ?
  ├ seenCredits : ?
  ├ SelectedItem : ?
  ├ SelectedItemSlot : ?
  ├ ShoulderEntityLeft : ?
  ├ ShoulderEntityRight : ?
  ├ Silent : ?
  ├ SleepingX : ?
  ├ SleepingY : ?
  ├ SleepingZ : ?
  ├ SleepTimer : ?
  ├ SpawnForced : ?
  ├ SpawnX : ?
  ├ SpawnY : ?
  ├ SpawnZ : ?
  ├ Tags : ?
  ├ Team : ?
  ├ UUID : ?
  ├ XpLevel : ?
  ├ XpP : ?
  ├ XpSeed : ?
  └ XpTotal : ?
```
> note:
> * ここでは通称としてEntityStorageと呼んでいるが、正式名称はOhMyDatである。
> * ここに記載されている情報は`dev/chen`ブランチを主として記載しているため、`master`ブランチとは差異がある場合があります。