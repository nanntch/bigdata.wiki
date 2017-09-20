# DATA ANALYTIC (Advance database)
ดร.กมล เกียรติเรืองกมลา kamol.ke@kmitl.ac.th

```
การวิเคราะห์ข้อมูล (เพื่อใช้ประโยชน์ทางธุรกิจ)
ex: ใช้วิเคราะห์ว่าลูกค้าชอบอะไรมากกว่าอะไรให้กับธนาคาร
องค์กรปัจจุบันควรทำ data analytic ทุกองค์กรทำงานบนข้อมูลข่าวสาร วงการแพทย์ก็ทำเหมือนกันเพื่อให้รักษาทัน 
```

## 1. STRATEGIC & DECISION
- องค์กรธุรกิจในปจบ.เติบโตจากการเรียนรู้ข้อมูลในอดีต **สั่งสมประสบการณ์** <br>

**ผลของการ data analytic**
- ใช้ในการวางแผนตัดสินใจ
- แบ่งกลุ่มลูกค้า
- ลด cost 
- วางแผนองค์กร

**TYPE**
- การวิจัยเชิงคุณภาพ
- **การวิจัยเชิงปริมาณ** 

ทำไม Data Analytic ถึงบูมในเมืองไทย?
```
เพราะนักการตลาดเอามาใช้วิเคราะห์ข้อมูลลูกค้า
```
CRM คืออะไร?
```
Customer Relationship Management การ service จะทำให้ลูกค้าอยู่กับองค์กรเรานาน ๆ 
```

## 2.
Customer Relationship Management การสร้างความพึงพอใจให้ลูกค้า และ สร้างผลกำไรที่ต่อเนื่องด้วยการรักษาความพอใจนั้น <br>

**สาเหตุที่ทำให้ crm ได้ถูกนำมาใช้เป็นกลยุทธ์ทางการตลาด**
- การสร้างความแตกต่าง เพื่อความได้เปรียบในการแข่งขัน (การคาดเดาโอกาสที่จะเกิดขึ้น)
- ความคาดหวังของลูกค้าที่สูงขึ้น (ทราบความต้องการของลูกค้า)

## 3. STRATEGIC TOOLS
การต้องรู้ว่าลูกค้าชอบ/ไม่ชอบอะไร เราต้องมีเครื่องมือ คือ การทำ BI (Business Intelligent)
- ในอดีตจะเชื่อซินแส
- ในปจบ.คนเชื่อถือผลลัพธ์จาก tools
**Dash board** 
- เพราะเราเขียนกราฟได้แค่ 3 มิติ เราเลยเอาแต่ละมิติของข้อมูลมาทำหลาย ๆ กราฟแล้วโชว์พร้อมกัน
**BI can't work without DATA**

## 4. 
**PYRAMID DATA**
```
Wisdom : ปรัชญา, แก่นความรู้ที่สูงสุดแล้ว (ในอนาคตถ้ามันลดลงเรื่อย ๆ ทุกปี)
   |
Knowledge : เหนือกว่า information (ลดลง30%ทุกๆปีเรื่อย ๆ ไป)
   |
Information System : ข้อมูลที่มีการประมวลผล
   |
Raw Data (ข้อมูลดิบ) : ข้อมูลแต่ละร้านค้าที่เก็บไว้ในแต่ละวัน
```
- **Information** = สารสนเทศ = คือการนำข้อมูลมาผ่านระบบการประมวลผล คำนวณต่าง ๆ
- SW ในปจบ.วิเคาะห์ข้อมูลให้ได้ **Knowledge** แล้ว
- BI/AI อาจจะสกัดได้ **Wisdom** ก็ได้ในอนาคต

**EX : BANK**
- ข้อมูลแต่ละสาขาในแต่ละวันเก็บที่นี่ **Operation database**
- เอามาเก็บที่คลังข้อมูล **Data Warehouse** ทุก transaction ต้องเก็บอย่างน้อย 7 ปี (ปชก.ไม่ต่ำกว่า 200 คนที่ทำงานกับ dw ใน 1 bank)
- การทำ report > **OLAP Server**
- เอาไปทำ **Dash board**

## 5. KNOWLEDGE MANAGEMENT
```
BIZ competitive ความได้เปรียบเชิงการแข่งขัน
Knowledge ---> Business Competitive Advantage
```
**ประโยชน์ของการทำ data analytic**
- วิเคราะห์การตลาดและการบริหารจัดการ   ex: ซื้อผ้าอ้อมกับเบียร์เลยเอาเชลล์มาวางข้างกัน
- การวิเคราะห์ความเสี่ยง   ex: bank ประเมิณความเสี่ยงว่าจะปล่อยสินเชื่อให้คนนั้นรึป่าว
- การตรวจจับการโกงหรือการใช้ที่ผิดปกติ   ex: data-mining เข้ามาช่วย predict การโกง
- การทำเหมืองข้อความและการวิเคราะห์เว็ป   ex: ถ้ารู้ว่าคนในพันทิปพูดถึงเทรนเสื้อผ้าแบบไหนอยู่ ใช้ text-mining
- การวิเคราะห์การยกเลิกการใช้บริการ   ex: การย้ายค่ายโทร.หลังจาก 1 ปี 2 เดือน
```
UP sell : ทำยังไงให้คนซื้อมากกว่า 1 ชิ้น อาจจะด้วยการลดราคา
Cost sell (X-Sell) : การขายพ่วง ex: McDonal, ATM+ประกันชีวิต, ร้านหนังสือ
```

**วิธีการวิเคราะห์หาข้อมูล**
- Classification Prediction
- Clustering Prediction
- Association Rule Prediction
- Machine Learning

**Knowledge Discovery = Data Mining**
หา pattern ได้ ก็จะรู้อนาคต ก็จะออกมาเป็น **Knowledge** ถ้าพล็อตกราฟ **information**
- **Data Mining**
  การทำเหมืองข้อมูล
  - 1.Real time
    ดึงข้อมูลจาก android เอาไปทำการวิเคราะห์ข้อมูล ex: google map
  - 2.Predictive Analytics
    คนไข้, ซื้อของ วิเคราะห์จาก **Unstructured format** (พวกข้อมูลรูปภาพ, เสียง, vid)
  - 3.Unstructured Data Analytics 
- **Other meaning**

## 6. APPLICATION
```
R : Opensource
SAS : เสียเงิน แพงมาก 
```

## 7. BIG DATA
```
รวมข้อมูล unstructured format ด้วย ข้อมูลทุกชนิดทุกที่มาสำคัญหมด อยากรู้ข้อมูลใน social ว่าอะไรเป็น trend 
เพราะมีข้อมูลวิ่งอยู่ใน social เป็นล้านๆ เพิ่มแบบ expo ในแต่ละปี 
ข้อมูลถูกส่งตลอดเวลา ทั้งจาก pnone, smartwatch หรืออื่น ๆ 
MByte 10^3 --> GByte 10^6--> TeraByte 10^9--> PetaByte 10^12
```
**4V Of BIG DATA** <br>
![](http://www.ibmbigdatahub.com/sites/default/files/infographic_file/4-Vs-of-big-data.jpg) <br>

**HADOOP** <br>
![](http://blog.agroknow.com/wp-content/uploads/2015/07/Hadoop_Ecosystem.jpg) <br>

**BIG DATA ARCHITECTURE** <br>
![](http://www.directbi.com/images/bigdata-bi.png) <br>

## 8. WEBSITE
![](http://bloggingolbermann.com/wp-content/uploads/2017/05/big-data-landscape-jul-4-2012_00111.png)

# DATA SCIENTIST
นักวิทยาศาสตร์ข้อมูล
**องค์ความรู้**
- เข้าใจ Statistic สถิติ
- ทำ data management ได้
- เข้าใจ Business process
![](https://indico.io/blog/wp-content/uploads/2015/06/data-scientist-venn-diagram.jpg)

# BIG DATA
ข้อมูลที่มีปริมาณมหาศาล และมีคุณสมบัติ 3 อย่าง 
- เยอะ
- หลากหลาย
- ท่วมท้น (ข้อมูลไหลเข้ามาเรื่อย ๆ )