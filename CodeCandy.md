# CodeCandyとは
プログラミング教育支援システムです。
オンラインコンパイラとして使えます。
エディタも搭載してあるので、このアプリ一つでプログラミングが始められます。

# 使用ツール
大まかな使用ツールについて明記していきます。
- Ruby v2.6.0
- Rails v5.1.4
- TypeScript
- Bootstrap3
- Docker
- DockerCompose

# 実行環境(推奨)
- ubuntu16.04
  - Ruby v2.6.0
  - Rails v5.1.4
  - node v8.10.0
  - docker
  - docker-compose

# 動作方法
ubuntu16.04で動かすことを推奨していますが、
centosやfedoraでも動作すると思います。  
以下はubuntuで動作させる場合のマニュアルです。  
__git__  
githubからリポジトリを取得します。  
```git
git clone git@github.com:shiotomo/code-candy.git
```
__PostgreSQL__  
ターミナルで、`sudo -u postgres psql`でログインしたあとに入力するコマンドです。  
ここではロールの作成を行います。  
```postgresql
create role code_candy with login createdb;
```
__Docker__  
Dockerは提出されたコードを実行するコンテナを作成するために利用します。  
docker-composeを利用してコンテナを管理しています。  
以下のコマンドを入力するだけで実行環境が構築できます。
```Docker
docker-compose build
```

__環境変数__  
環境変数は.envファイルを作成し、その中に記述してあげます。
プロジェクトのルートに.envファイルを作成し、以下の内容を記述してあげます。
.env_sampleを見本に作成してください。

__cmd__  
Railsプロジェクトを動作させる方法です。
```
bundle install --path vendor/bundle
bundle exec rails db:create
bundle exec rails db:migrate
yarn install
bundle exec foreman start
```
