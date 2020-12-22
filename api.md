# API
## DamageAPI
実行者のエンティティにダメージを与えます。

実行者はHealthを持つEntityである必要があります。

#### 使い方
storage `lib:`に引数を入れ、ダメージを与えたい対象を実行者にしてfunction `lib:damage/`を実行することでダメージを与えることが可能です。

#### 引数
|NBTPath                 |型                                     |説明                           |
|:---------------------- |:------------------------------------- |:----------------------------- |
|Argument.Damage         |float                                  |与えるダメージ                 |
|Argument.ArrakType      |`"Physical"`/`"Magic"`                 |ダメージの第一属性             |
|Argument.ElementType    |`"None"`/`"Fire"`/`"Water"`/`"Thunder"`|ダメージの第二属性             |
|Argument.DisableParticle|boolean                                |パーティクルを無効化するか否か |
|Argument.BypassArmor    |boolean                                |防御力/防具強度を無視するか否か|
|Argument.BypassResist   |boolean                                |耐性エフェクトを無視するか否か |

Note: 実装の都合上、function `lib:damage/`を呼び出してもArgumentはリセットされない為、実行後にリセットすること。

リセット方法は例を参照。

#### 例
```mcfunction
# 引数の設定 // 慣れている場合はdata mergeを使っても構わない
    # 与えるダメージ = 7.5
        data modify storage lib: Argument.Damage set value 7.5f
    # 第一属性
        data modify storage lib: Argument.AttackType set value "Magic"
    # 第二属性
        data modify storage lib: Argument.ElementType set value "Thunder"
    # パーティクルを無効化するか否か
        data modify storage lib: Argument.DisableParticle set value false
    # 防御力/防具強度を無視するか否か
        data modify storage lib: Argument.BypassArmor set value false
    # 耐性エフェクトを無視するか否か
        data modify storage lib: Argument.BypassResist set value false
# 範囲5m以内のゾンビを対象に
    execute at @s as @e[type=zombie,distance=..5] run function lib:damage/
# リセット
    data remove storage lib: Argument
```

## HealAPI
Work In Progress...

## MPAPI
Write In Progress...

## EntityLinkAPI
Work In Progress...