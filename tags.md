- [HurtEntity](#HurtEntity)
  - [例](#例)
- [OnGround](#OnGround)
  - [例](#例-1)
- [(未実装の敵用タグ)](#(未実装の仲間用タグ))
  - [例](#例-2)
- [(未実装の仲間用タグ)](#(未実装の仲間用タグ))
  - [例](#例-3)

## HurtEntity
ダメージを受けたEntityに付与されるタグです。

使用の際はdistanceをつける事を推奨。

#### 例
```mcfunction
# 100ブロック以内のダメージを受けたモブとして"Ouch!"と出力する
    execute at @a as @e[tag=HurtEntity,distance=..100] run say Ouch! 
```

## OnGround
何かしらの上に立っているプレイヤーに付与されるタグです。

プレイヤー以外のEntityには付与されないので注意。

#### 例
```mcfunction
# 地面に立っているプレイヤーとして"Stand!"と出力する
    execute as @a[tag=OnGround] run say Stand!
```

## (未実装の仲間用タグ)
このタグを付与されているEntityは仲間として扱われます。
範囲攻撃に巻き込みたくないEntityを作りたい際に使用します。

#### 例
```mcfunction
# 10ブロック以内の仲間扱いEntityとして"Friend!"と出力
    execute at @a as @e[tag=(未実装の仲間用タグ),distance=..10] run say Friend! 
```

## (未実装の敵用タグ)
このタグを付与されているEntityは敵として扱われます。
本来敵対Entityではないもの(armor_standなど)を敵として使いたい際に使用します。

#### 例
```mcfunction
# 10ブロック以内の敵扱いEntityとして"Enemy!"と出力
    execute at @a as @e[tag=(未実装の敵用タグ),distance=..10] run say Enemy!
```