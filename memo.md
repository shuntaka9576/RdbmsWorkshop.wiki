# MySQL
## 「-t」オプションについて
### 利用例
```
mysql-index:
	mysql -h $(MYSQL_ENDPOINT) -u root -pPassw0rd -t -e "source ./sql/createdata.sql;show warnings;commit;";
	mysql -h $(MYSQL_ENDPOINT) -u root -pPassw0rd -t -e "source ./sql/verification.sql;show warnings;commit;";
```
### 説明
-tオプションは、リダイレクトで実行結果を出力する際に、テーブル形式でだすオプション
### 参考
[-t (--table) オプションを利用する](https://db.just4fun.biz/?MySQL/mysql%E3%82%B3%E3%83%9E%E3%83%B3%E3%83%89%E3%81%A7%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%AB%E5%87%BA%E5%8A%9B%E3%81%97%E3%81%9F%E6%99%82%E3%82%82%E8%A1%A8%E5%BD%A2%E5%BC%8F%E3%81%A7%E5%87%BA%E5%8A%9B%E3%81%97%E3%81%9F%E3%81%84)
