twitterのdumpデータのダウンロード

https://github.com/neo4j-graph-examples/twitter-v2/tree/main/data

docker-compose upを行った状態で、dockerの中のbashに入る

`docker-compose exec neo4j bash`

dockerの中のディレクトリーで繋がっているvolumes/neo4j/dataの中にloadしたいデータを付け加える

`volumes/neo4j/data/data_dump/twitter-v2-43.dump`

データの追加方法

`neo4j-admin load --from=/data/data_dump/twitter-v2-43.dump --database=twitter --force --verbose`


cypher-shellへの入り方
 `cypher-shell -u neo4j -p password`
