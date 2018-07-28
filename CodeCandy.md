# CodeCandyとは
プログラミング教育支援システムです。
オンラインコンパイラとして使えます。
エディタも搭載してあるので、このアプリ一つでプログラミングが始められます。

# 使用ツール
大まかな使用ツールについて明記していきます。
- Ruby v2.5.1
- Rails v5.1.4
- jQuery
- Bootstrap3
- Docker

# 実行環境(推奨)
- ubuntu16.04
  - Ruby v2.5.1
    - Rails v5.1.4
    - bundler
  - node v8.10.0
  - docker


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
swiftのイメージを使います。  
```Docker
docker pull swift
docker run swift
docker commit [ID] codecandy/compile
docker build -t codecandy/compile .
```
[ID]は`docker run`したコンテナのIDを入力します。
IDは`docker ps -a`で確認することができます。  

__環境変数__  
環境変数は.envファイルを作成し、その中に記述してあげます。
プロジェクトのルートに.envファイルを作成し、以下の内容を記述してあげます。
```
TWITTER_CONSUMER_KEY    = CONSUMER KEYをここに記述
TWITTER_CONSUMER_SECRET = CONSUMER SECRETをここに記述
```

__cmd__  
Railsプロジェクトを動作させる方法です。
```
bundle install --path vendor/bundle
bundle exec rails db:create
bundle exec rails db:migrate
bundle exec rails s -b=0.0.0.0
```
