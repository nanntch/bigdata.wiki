```
- developed by Facebook
- designed to enable easy data summarization
- ad-hoc querying and analysis of large volumes of data
- Hive QL (based on SQL + Java)
- Meta Store = Schema (Metadata)
- Meta Store เก็บโครงสร้างอยู่ สำคัญ ๆ Spark/Impala ก็ยังต้องใช้อยู่
```
![](http://www.w3ii.com/hive/hive_architecture.jpg)<br>

### HiveQL
```java
SELECT * FROM t where t.c = 'xyz'
SELECT t1.c2 FROM t1 JOIN t2 ON (t1.c1 = t2.c1)
SELECT t1.c1, count(1) from t1 group by t1.c1

USE database;
SHOW DATABASES;
SHOW TABLES;
DESCRIBE (FORMATTED|EXTENDED) table;
CREATE DATABASE db_name;
DROP DATABASE db_name (CASCADE);
```

### Hive Built-in Functions
```java
round(2.6) => 3.0        //returns the rounded BIGINT value of the double
floor(2.6) => 2.0        //returns the maximum BIGINT value that is equal or less than the double
ceil(2.6) => 3.0         //ปัดขึ้น
rand(), rand(int seed)   //returns a random number
concat(string A, string B,...)           //Forexample, concat('foo', 'bar') results in 'foobar'
substr(string A, int start)              //substr('foobar', 4) results in 'bar'
substr(string A, int start, int length)  //substr('foobar', 4, 2) results in 'ba'
```

**Running Hive**
```
Hive Shell

Interactive
   hive
Script
   hive -f myscript
Inline
   hive -e 'SELECT * FROM mytable'
```

**Hive Tables**
```java
Managed- CREATE TABLE                 // =  move
External- CREATE EXTERNAL TABLE       //point location ชี้ไปที่ข้อมูลใน HDFS

ตัวอย่าง
CREATE EXTERNAL TABLE external_Table (dummy STRING)
LOCATION '/user/notroot/external_table';
```

```java
CREATE EXTERNAL TABLE weblogTest(host STRING, time STRING, method STRING, object STRING, size STRING )ROW FORMAT SERDE 'org.apache.hadoop.hive.contrib.serde2.RegexSerDe' WITH SERDEPROPERTIES ("input.regex" = "([^\\s]+) - - \\[(.+)\\] \"([^\\s]+) (/[^\\s]*) HTTP/[^\\s]+\" [^\\s]+ ([0-9]+)") STORED AS TextFile LOCATION "/user/cloudera/weblog"
```

```
Dropping External Table using Hive:-
Hive will delete metadata from meta-store
Hive will NOT delete the HDFS file
You need to manually delete the HDFS file
```

### LAB
**Loading Data using Hive**
```java
@quickstart:

hive       //เข้าไปอยู่ใน hive แล้วนะ
```

**Quit from Hive**
```java
hive> quit;

quit; << ออกจาก hive
ctrl p + q
sudo docker ps
sudo docker commit id
```

**Create Hive Table**
```java
hive> CREATE TABLE test_tbl(id INT, country STRING) ROW FORMAT DELIMITED FIELDS TERMINATED BY ',' STORED AS TEXTFILE;
```

**Alter and Drop Hive Table**
```java
hive> alter table test_tbl add columns (remarks STRING);
hive> describe test_tbl;
hive> drop table test_tbl;
```

**for run**<br>
```hadoop jar wordcount.jar.2 org.myorg.WordCount /user/cloudera/input/pg2600.txt /user/cloudera/output/wordcount2```

[SQL Tutorial](https://www.w3schools.com/sql/sql_orderby.asp)