- [乱数ライブラリ](#乱数ライブラリ)
  - [疑似乱数生成](#疑似乱数生成)
    - [使い方](#使い方)
    - [例](#例)
  - [固定確率predicates](#固定確率predicates)
    - [使い方](#使い方-1)
    - [例](#例-1)
- [攻撃元Entity探索実装](#攻撃元entity探索実装)
  - [使い方](#使い方-2)
  - [例](#例-2)
- [死亡チェックpredicate](#死亡チェックpredicate)
    - [使い方](#使い方-3)
    - [例](#例-3)
- [天候チェックpredicate](#天候チェックpredicate)
    - [使い方](#使い方-4)
    - [例](#例-4)
- [ディメンションチェックpredicate](#ディメンションチェックpredicate)

## 乱数ライブラリ
### 疑似乱数生成
乱数を取得します

#### 使い方
`execute store result ... run function lib:random/`

> 乱数として生成される値は`0`~`65535`までの範囲です。

#### 例
```mcfunction
# 30%の確率で「pass!」と出力するコマンド
    execute if predicate lib:random_pass_per/30 run say pass!
```

### 固定確率predicates
指定した確率でtrueを返すpredicateです。

#### 使い方
`execute if predicate lib:random_pass_per/<確率>`

`@a[predicate=lib:random_pass_per/<確率>`

> 確率に指定可能な値は`1` ~ `99`までの範囲です。

#### 例
```mcfunction
# 30%の確率で「pass!」と出力するコマンド
    execute if predicate lib:random_pass_per/30 run say pass!
```

## 攻撃元Entity探索実装
そのtickにそのプレイヤーを攻撃したEntityを特定する実装です。

### 使い方
```mcfunction
execute as @e[type=#lib:living,type=!player,tag=AttackedEntity,distance=..150] if score @s AttackedEntity = @a[tag=this,limit=1] AttackedEntity
```

### 例
```mcfunction
# 攻撃してきたEntityが「attack!」と出力するコマンド
    execute as @e[type=#lib:living,type=!player,tag=AttackedEntity,distance=..150] if score @s AttackedEntity = @a[tag=this,limit=1] AttackedEntity run say attack!
```

## 死亡チェックpredicate
対象のプレイヤーが死亡中の場合trueを返すpredicateです。

#### 使い方
`execute if predicate lib:is_death`

`@a[predicate=lib:is_death`

#### 例
```mcfunction
# 生存者のみが「alive!」と出力するコマンド
    execute as @a unless predicate lib:is_death run say alive!
    execute as @a[predicate=!lib:is_death] run say alive!
```

## 天候チェックpredicate
天候が指定した天候の場合trueを返すpredicateです。

#### 使い方
`execute if predicate lib:weather/is_<sunny|raining|thundering>`

#### 例
```mcfunction
# 天候が雨の場合のみ「rain!」と出力するコマンド
    execute if predicate lib:weather/is_raining run say rain!
```

## ディメンションチェックpredicate
Work In Progress...