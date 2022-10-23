Welcome to the clean_network wiki!

##  Docker イメージの作成

docker-compose.yml があるディレクトリで下記コマンドを実行します。
すると、Docker Image が作成される。

```bash
docker-compose build
```

### FastAPI のインストール

依存パッケージをインストールします

```bash
docker-compose run --entrypoint "poetry install" fastapi
```

新しい Python パッケージを追加した場合は下記コマンドで再ビルドをします

```bash
docker-compose build --no-cache
```

## 実行

- 初回

```bash
docker-compose up
```

- 2 回目以降の実行
 Docker イメージの作成やFastAPI のインストールができていれば、これだけでよい。

```bash
docker-compose up --remove-orphans
```

するとサーバが立ち上がる

- Neo4jにアクセスするときは

http://localhost:57474/browser/

初回ログインの時は
「Connect URL」には「bolt://localhost:57687」を、「Username」には「neo4j」を入力。
https://mlog.wlaboratory.com/entry/category/tools/db/neo4j/setup-neo4j-with-docker

- fastapiにアクセスするときは

http://localhost:8000/docs 

サーバが立ち上がった状態で別ウィンドウでターミナルを起動

サーバーのneo4jのbashにアクセス
```bash
docker-compose exec neo4j bash
```

サーバーのfastapiのbashにアクセスして実行
```bash
docker-compose exec fastapi bash
poetry run python ファイル名
```

そのままターミナルで実行
```bash
docker-compose run --entrypoint "poetry run python ファイル名" fastapi
```


## 必要に応じて行う処理

### パッケージのインストール

追加でインストールする場合

例えば、py2neo をインストールする

```bash
docker-compose run --entrypoint "poetry add py2neo" fastapi
```