## チートシート

- 公式ドキュメント[公式ドキュメント](https://neo4j.com/docs/cypher-refcard/current/)

- [Neo4j 1日触ってみた備忘録](https://qiita.com/daisuke_high_185/items/713c7ae3f7de511600ef)


## ユニーク制約の作成
Lable"Person"のProperty"name"にユニーク制約をつけることで名前が重複する人の登録を防ぐことが可能

- 制約の作成<br>
`CREATE CONSTRAINT ON (p:person) ASSERT p.name IS UNIQUE`
- 作成した制約を削除<br>
`DROP CONSTRAINT ON (p:person) ASSERT p.name IS UNIQUE`
- 制約の確認<br>
`CALL db.constraints`

## 全ノードの削除

`MATCH (n) DETACH DELETE n`