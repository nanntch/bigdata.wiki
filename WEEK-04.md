```
post_it_it_post@hadoop-docker:~$ sudo docker images
ดูว่าเราเคย commit อะไรไปบ้าง

### sudo docker exec -it 25cd182c054e bash
เข้าไปจากที่รันแล้ว

### create table test_tbl(id int, country string) row format delimited fields terminated by ',' stored as textfile;
>> stored as textfile เก็บเป็น txt file ค่าแต่ละค่าคั่นด้วย comma(,) เก็บเป็น row

### insert into test_tbl values(1,'Thailand');

### alter table test_tbl add columns (remarks STRING);
add columns

ต่อจาก Slide
quickstart => mysql -u root -p
Enter password : cloudera

mysql> show databases;


```
