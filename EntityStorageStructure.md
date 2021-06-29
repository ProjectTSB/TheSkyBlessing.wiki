# EntityStorageの構造について
```
root : entity
└ MobData : Compound
   ├ Attack : Compound
   │ ├ Base : double
   │ ├ Physical : double
   │ ├ Magic : double
   │ ├ None : double
   │ ├ Fire : double
   │ ├ Water : double
   │ └ Thunder : double
   │
   └ Defense : Compound
      ├ Base : double
      ├ Physical : double
      ├ Magic : double
      ├ None : double
      ├ Fire : double
      ├ Water : double
      └ Thunder : double

root : player
├ Name : String
├ LostItems : Item[]
├ Modifiers : Compound
│ ├ Heal : double
│ ├ MPRegen : double
│ ├ Attack : Compound
│ │ ├ Base : double
│ │ ├ Physical : double
│ │ ├ Magic : double
│ │ ├ None : double
│ │ ├ Fire : double
│ │ ├ Water : double
│ │ └ Thunder : double
│ │
│ ├ Defense : Compound
│ │ ├ Base : double
│ │ ├ Physical : double
│ │ ├ Magic : double
│ │ ├ None : double
│ │ ├ Fire : double
│ │ ├ Water : double
│ │ └ Thunder : double
│ │ 
│ └ Modifier : Compound
│    ├ Heal : double[]
│    ├ MPRegen : double[]
│    ├ Attack : Compound
│    │ ├ Base : double[]
│    │ ├ Physical : double[]
│    │ ├ Magic : double[]
│    │ ├ None : double[]
│    │ ├ Fire : double[]
│    │ ├ Water : double[]
│    │ └ Thunder : double[]
│    │
│    └ Defense : Compound
│       ├ Base : double[]
│       ├ Physical : double[]
│       ├ Magic : double[]
│       ├ None : double[]
│       ├ Fire : double[]
│       ├ Water : double[]
│       └ Thunder : double[]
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