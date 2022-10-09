## チートシート

- [公式ドキュメント](https://neo4j.com/docs/cypher-refcard/current/)

- [Neo4j 1日触ってみた備忘録](https://qiita.com/daisuke_high_185/items/713c7ae3f7de511600ef)

- [逆引きcypher](https://gist.github.com/ykst/60ecf2b21fc1ed937ec01af163fdf6a0#file-cypher-md)

- [neo4j 実例で学ぶCypher -2-](https://qiita.com/nakamura-tsuyoshi/items/5ae38b04373a224d9a34)

## ユニーク制約の作成
Lable"Person"のProperty"name"にユニーク制約をつけることで名前が重複する人の登録を防ぐことが可能

- 制約の作成<br>
`CREATE CONSTRAINT ON (p:person) ASSERT p.twitter_id IS UNIQUE`
- 作成した制約を削除<br>
`DROP CONSTRAINT ON (p:person) ASSERT p.twitter_id IS UNIQUE`
- 制約の確認<br>
`CALL db.constraints`

## 全ノードの削除

`MATCH (n) DETACH DELETE n`

## ノードの作成
```
CREATE (
  :person{
    name:'しまぶーのIT大学'
    ,twitter_id:11111111111}
)
```

## リレーションの作成
```
MATCH (
    m:person{twitter_id:11111111111}),
    (n:person{twitter_id:22222222222}) 
MERGE
    (n)-[:follow]->(m);
```
CREATEではなくMERGEを使うと重複がなくなる