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
## 外部キー制約ついて
### 全体
```sql
CREATE TABLE film_category (
  film_id SMALLINT UNSIGNED NOT NULL,
  category_id TINYINT UNSIGNED NOT NULL,
  last_update TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (film_id, category_id),
  CONSTRAINT fk_film_category_film FOREIGN KEY (film_id) REFERENCES film (film_id) ON DELETE RESTRICT ON UPDATE CASCADE,
  CONSTRAINT fk_film_category_category FOREIGN KEY (category_id) REFERENCES category (category_id) ON DELETE RESTRICT ON UPDATE CASCADE
)ENGINE=InnoDB DEFAULT CHARSET=utf8;
```
### 該当箇所
```sql
CONSTRAINT fk_film_category_film FOREIGN KEY (film_id) REFERENCES film (film_id) ON DELETE RESTRICT ON UPDATE CASCADE,
CONSTRAINT fk_film_category_category FOREIGN KEY (category_id) REFERENCES category (category_id) ON DELETE RESTRICT ON UPDATE CASCADE
```
### 解説
#### 文法解説
CONSTRAINT fk_department_id・・・制約の名前  
FOREIGN KEY (department_id)・・・どのカラムにキーを制約つけるのか（参照元）  
REFERENCES departments (department_id)・・・どのテーブルのどのカラムを参照するか（参照先）  
ON DELETE RESTRICT・・・参照先をdeleteするときエラーにする  
ON UPDATE RESTRICT・・・参照先をupdateするときエラーにする  
ON DELETE SET NULL・・・参照先deleteすると参照元がnullにする  
ON UPDATE CASCADE・・・参照先をupdateすると参照元も同じupdateがされる  
#### 例題の解説
```
ON DELETE RESTRICT
```
`film`の`film_id`もしくは`category`の`category_id`が削除された場合エラー
![キャプチャ](https://user-images.githubusercontent.com/12817245/54080916-04daeb00-433e-11e9-9f21-863a880ffffa.PNG)
```
ON UPDATE CASCADE
```
`film`の`film_id`もしくは`category`の`category_id`が更新され場合、`film_category`もアップデートされる  
![image](https://user-images.githubusercontent.com/12817245/54080976-7e270d80-433f-11e9-8260-27998e57d767.png)