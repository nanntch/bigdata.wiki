### 16 AUG 2017
```
@hadoop-docker << อยู่ในdocker
@quickstart << อยู่ใน couldera

sudo docker images << ดูชื่ออิมเมจ ว่าเราเคยทำอะไรไปบ้าง commit อะไรไว้
sudo docker ps << มีอะไรรันอยู่บ้าง process
```
```
GFS (Google file system)
HD (Hadoop distributed File System) เก็บแบบกระจาย
HBase 
Run = Start
```

## HDFS
```
HDFS = Disk สร้างโฟลเดอร์ อัพโหลด
เพราะมันจะต้องเก็บอย่างน้อยสามที่ ไปเก็บไว้ที่อื่น สมมติเซฟเวอร์1เครื่องเจ๊ง มันยังทำงานต่อได้ ถ้าเราโยนไฟล์เข้าไปมันจะ copy อีก2 ที่
replicated = copy (ต้องไว้คนละเครื่องด้วย)
แบ่งเป็น Block 64 MB def.
Master เก็บ name node(keep index, Meta data ข้อมูลนี้อยู่ที่ไหน ข้อมูลจริงๆ เก็บที่ dataNode) 
/Slave เก็บ Data Node มีเยอะๆ (1 Master 'n' slaves)
+ ถ้ามันเจ๊งก็ยังมีข้อมูลสำรองอยู่
```
```
HDFS (ดูแบบทั้งหมด ไม่มี structure)
1. แบ่งเป็น Block
2. copy
3. กระจายเก็บแต่ละที่
```

## Psh file on Hadoop
```
wget   //โหลดไฟล์มา
yum install wget   //เพื่อติดตั้ง wget (ติดตั้งครั้งเดียว)
wget http://files.grouplens.org/datasets/movielens/ml-latest-small.zip
hadoop fs -put ml-100k.zip /user/cloudera/input
-put คือเอาไฟล์เข้า ถ้าจะเอาเข้า hadoop ก็ต้องมีคำสั่ง hadoop อยู่ข้างหน้า
```

```
(Docker(Cloudera (hadoop / HDFS) ) )
```

## คำสั่ง
```
hdfs dfs << ใช้ได้เหมือนกัน
hdfs dfs -put ml-latest-small.zip /user/cloudera/input
hdfs dfs -put ml-latest-small.zip /user/cloudera/output   //ไม่มีfolder มันเลยสร้างขึ้นมาให้
hdfs dfs -mkdir /user/cloudera/output
hdfs dfs -put ml-latest-small.zip /user/cloudera/output/ml-latest-small.zip
```

## HBase
```
เข้าถึงเฉพาะข้อมูลที่อยากได้ มี semi-structure
dictionnary
```

## RDBMS
```มี structure```


# คำสั่ง HBase
```
[root@quickstart /]# **hbase shell ** << เข้ามาใน HBase
hbase(main):001:0> **list**
TABLE                                                                                                               
0 row(s) in 0.2800 seconds
hbase(main):002:0> **status**
1 active master, 0 backup masters, 1 servers, 0 dead, 2.0000 average load
hbase(main):003:0> **version**
1.2.0-cdh5.7.0, rUnknown, Wed Mar 23 11:39:14 PDT 2016
```
```
hbase> t = create 't', 'cf'
hbase> t = get_table 't'  คิวรี่ ต้องบอก row / column ด้วย
hbase> t.put 'r', 'cf:q', 'v' เพิ่มแถว
hbase> t.scan ปริ้นออกมา
hbase> t.help 'scan'
hbase> t.enable
   hbase> t.flush
   hbase> t.disable
   hbase> t.drop
```
```
ออกจาก hbase
exit
ออกจาก cdr 
ctrl p + ctrl q
```
```
create ‘tableName’, ’colFamily คอลัมแฟมิลี่’

ถ้าหลุดออกมาจนถึง docker จะเข้า hbase shell มันจะรันซ้ำไม่ได้
4. Check Running image -> ** sudo docker ps **
? Container ID
5. Run image -> ** sudo docker run –hostname=<<image name>> .. **
? @quickstart
 or
 attach image -> ** sudo docker exec -it <<CONTAINER ID>> bash **
? @quickstart

>>> WORK <<<
hbase shell
ได้เลย
```