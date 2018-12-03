__Q.`sudo -u postgres psql`が出来ない__  
A. PostgreSQLの設定を変更してください。
環境構築マニュアル通りにPostgreSQLを導入した場合は以下の位置のconfファイルを変更します。
```
sudo vim /etc/postgresql/9.5/main/pg_hba.conf
```
ファイル内にある以下の行を変更します
```
# "local" is for Unix domain socket connections only
local all all peer  #この行をコメントアウト
local all all trust #この行を追加
```
その後PostgreSQLを再起動します。
```
sudo systemctl restart postgresql
```
__Q.指定されたdockerイメージが作成が出来ない__  
A. cloneしてきたプロジェクト名を`code-candy`から`codecandy`に変更してください。  
```bash
mv code-candy codecandy
``` 

