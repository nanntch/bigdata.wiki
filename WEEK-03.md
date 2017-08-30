### 23 AUG 2017 ###

[HDFS] Hadoop Distibusted Filed System
เป็นก้อน ไล่ไปเรื่อย ๆ กว่าจะได้ข้อมูล ไม่สามารถเข้าถึงได้เลย ต่างกับ Hbase

1.NameNode(is Service)
2.Secondary NameNode
3. 4. 5. DataNode(3 เครื่องคนละที่ [_] [_] [_])

	NameNode 1 เป็น Master 1 
	DateNode 3 Worker(Slave)

Hadoop 1.0 
มี 2 ส่วน
HDFS(Storage)	|	Map reduce(processing) 

Hadoop 2.0 
เพิ่ม YARN(Storage สามารถมี processing หลายๆ รูปแบบมาประมวลผลได้) 
Service ของ YARN ทีเพิ่มเข้ามาในฝั่ง Master (ติดตั้งที่มาสเตอร์)
	- Resource Manager ดูแลทั้ง Cluster >> 1RM:1Cluster
Service ของ YARN ทีเพิ่มเข้ามาในฝั่ง Worker 
	- Node Manager >> 1NM:1Node (container ตัวทำงาน) ตรวจสอบเฉพาะ Node ของมัน
ทุก Node Manager ติดต่อกับ RM

** MapReduce เป็นวิธีการที่ง่าย คิด by Google 
มี Map , reduce
return information 


### OOZiE ###
Work Flow ที่เรากำหนดเวลาและขั้นตอนในการทำแต่ละงานได้
เป็นตัวควบคุมการทำงาน คุมโฟลว์
เป็น if else เหมือน flow chart

### HIVE ###
*Hive ต้องเข้าใน Cloudera >> @Quickstart

HiveQL คล้าย ๆ SQL + Java
Meta Store = Schema (Metadata)
Meta Store เก็บโครงสร้างอยู่ สำคัญ ๆ Spark/Inplara ก็ยังต้องใช้อยู่

Create table = move
Create external table = point location ชี้ไปที่ข้อมูลใน HDFS
1.ระบุ db ที่จะใช้
2.
3.

quit; << ออกจาก hive
ctrl p + q
sudo docker ps
sudo docker commit id

**for run
hadoop jar wordcount.jar.2 org.myorg.WordCount /user/cloudera/input/pg2600.txt /user/cloudera/output/wordcount2

