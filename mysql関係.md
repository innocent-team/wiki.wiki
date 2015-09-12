
## mysqldumpslow

`/etc/my.cnf` に

```
[mysqld]
slow_query_log = 1
slow_query_log_file = mysql-slow.log
long_query_time = 0.5 #slow query time
```

すると吉。timeを0にすると全部のクエリ解析できます。

そして

```shell
$ mysqldumpslow -s t mysql-slow.log > slow-parsed.log
```

とかでクエリあたりにかかる時間がわかる。

## 初期状態でデータベースを選択

rootさんのpasswordというパスワードでisuconデータベースを見る場合

```shell
$ mysql -uroot -ppassword isucon
```

## schemaを見る

```mysql
show full columns from (table名);
```

でスキーマが見れる。