## DS512
## ระบบทำนายผลการเรียนเชิงล่วงหน้าเพื่อลดอัตราการสอบตกของนักเรียน (Early Student Performance Prediction System
# 1. บทนำ (Introduction)
ในปัจจุบัน สถาบันการศึกษามีความท้าทายในการลดอัตราการสอบตกและเพิ่มผลสัมฤทธิ์ทางการเรียนของนักเรียน การทราบผลการเรียนหลังสิ้นสุดภาคการศึกษาอาจสายเกินไปสำหรับการแก้ไขปัญหา ดังนั้นการนำเทคนิคด้าน Data Science และ Machine Learning มาใช้ในการวิเคราะห์ข้อมูลนักเรียนเพื่อทำนายผลการเรียนล่วงหน้า จะช่วยให้ครูและผู้บริหารสามารถระบุนักเรียนที่มีความเสี่ยงต่อการสอบตกได้ตั้งแต่เนิ่น ๆ และวางแผนช่วยเหลือได้อย่างเหมาะสม
โครงการนี้มุ่งเน้นการพัฒนาระบบทำนายผลการเรียนของนักเรียนจากข้อมูลพื้นฐาน เช่น เพศ ประเภทอาหารกลางวัน ระดับการศึกษาของผู้ปกครอง และคะแนนในรายวิชาต่าง ๆ เพื่อสนับสนุนการตัดสินใจเชิงข้อมูล (Data-Driven Decision Making) ในสถานศึกษา

# 2. วัตถุประสงค์ (SMART Objectives)
Specific
พัฒนาระบบ Machine Learning สำหรับทำนายว่านักเรียนมีความเสี่ยงสอบตกหรือไม่
Measurable
สร้างโมเดลที่มีความแม่นยำ (Accuracy) ไม่น้อยกว่า 80%
Achievable
ใช้ข้อมูล Student Performance Dataset ที่มีข้อมูลเพียงพอสำหรับการวิเคราะห์และสร้างโมเดล
Relevant
ช่วยให้โรงเรียนสามารถระบุนักเรียนกลุ่มเสี่ยงและวางแผนช่วยเหลือก่อนเกิดการสอบตก
Time-bound
ดำเนินการพัฒนา วิเคราะห์ข้อมูล และประเมินผลภายในระยะเวลา 1 ภาคการศึกษา

# 3. ตั้งคำถาม ระบุ Metric และ KPI และรวบรวมข้อมูลที่เกี่ยวข้อง
Business Question
3.1	ปัจจัยใดส่งผลต่อผลการเรียนของนักเรียนมากที่สุด
3.2	สามารถทำนายได้หรือไม่ว่านักเรียนคนใดมีความเสี่ยงสอบตก
3.3	นักเรียนกลุ่มใดควรได้รับการช่วยเหลือก่อนเป็นลำดับแรก
3.4	ประเภทอาหารกลางวัน ระดับการศึกษาของผู้ปกครอง และการเตรียมสอบ มีผลต่อคะแนนหรือไม่
Metric
Model Performance Metrics
•	Accuracy
•	Precision
•	Recall
•	F1-Score
•	Confusion Matrix
Business Metrics
•	อัตราการสอบตก (Fail Rate)
•	คะแนนเฉลี่ยรายวิชา
•	จำนวนนักเรียนกลุ่มเสี่ยง
KPI
KPI	เป้าหมาย
Accuracy ของโมเดล	≥ 80%
Recall สำหรับกลุ่มเสี่ยง	≥ 85%
อัตราการสอบตกลดลง	≥ 10%
การระบุนักเรียนกลุ่มเสี่ยงได้ล่วงหน้า	≥ 90%

# 4. แหล่งที่มาของข้อมูล (Data Source)
Dataset
Student Performance Dataset
แหล่งข้อมูลประกอบด้วย
•	Gender (เพศ)
•	Race/Ethnicity
•	Parental Level of Education
•	Lunch Type
•	Test Preparation Course
•	Math Score
•	Reading Score
•	Writing Score
แหล่งดาวน์โหลด
•	Kaggle Student Performance Dataset
Link : https://www.kaggle.com/datasets/spscientist/students-performance-in-exams?fbclid=IwY2xjawV0hxhleHRuA2FlbQIxMABwZG9mBWJyaWQRMW8ybm5ycEk0OUR2TDMzSzlzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEfM-hTVzYmhYGygorsBj4R6cPtwLA8bP0f37ZGwsVLoMlsz11nZR0avv2TlsY_aem_cmGhA2ZAR4RZ1ZPQrFwJCA

# 5. Students Performance Dataset Data Dictionary

| Column Name | Data Type | Description | Values / Range |
|------------|-----------|-------------|----------------|
| gender | Categorical | เพศของนักเรียน | female, male |
| race/ethnicity | Categorical | กลุ่มเชื้อชาติ/ชาติพันธุ์ | group A, group B, group C, group D, group E |
| parental level of education | Categorical | ระดับการศึกษาสูงสุดของผู้ปกครอง | bachelor's degree, master's degree, associate's degree, some college, high school, some high school |
| lunch | Categorical | ประเภทอาหารกลางวัน | standard, free/reduced |
| test preparation course | Categorical | การเข้าร่วมหลักสูตรเตรียมสอบ | completed, none |
| math score | Integer | คะแนนสอบวิชาคณิตศาสตร์ | 0 - 100 |
| reading score | Integer | คะแนนสอบวิชาการอ่าน | 0 - 100 |
| writing score | Integer | คะแนนสอบวิชาการเขียน | 0 - 100 |
| Average_Score | Float | ค่าเฉลี่ยของ Math, Reading และ Writing | 0.00 - 100.00 |
| Pass_Status | Binary | สถานะการผ่านเกณฑ์ | 0 = Fail, 1 = Pass |
| Performance_Tier | Categorical | ระดับผลการเรียน | At-Risk, Medium, High |
| Round | Float | Average Score ที่ปัดเศษ 2 ตำแหน่ง | 0.00 - 100.00 |
# 6. Key Findings
จากการวิเคราะห์ข้อมูลพบว่า
1. ประเภทอาหารกลางวันส่งผลต่อผลการเรียน
นักเรียนที่ได้รับอาหารกลางวันแบบ Standard มีคะแนนเฉลี่ยสูงกว่านักเรียนที่ได้รับ Free/Reduced Lunch ในทุกวิชา
2. การเตรียมสอบช่วยเพิ่มคะแนน
นักเรียนที่เข้าร่วม Test Preparation Course มีคะแนนเฉลี่ยสูงกว่ากลุ่มที่ไม่ได้เข้าร่วมอย่างชัดเจน
3. ระดับการศึกษาของผู้ปกครองมีความสัมพันธ์กับผลการเรียน
นักเรียนที่ผู้ปกครองมีการศึกษาระดับปริญญาตรีหรือสูงกว่ามีแนวโน้มได้คะแนนเฉลี่ยสูงกว่า
4. คะแนนรายวิชามีความสัมพันธ์กันสูง
คะแนน Math, Reading และ Writing มีความสัมพันธ์เชิงบวก ทำให้นำมาใช้ในการพัฒนาโมเดลได้อย่างมีประสิทธิภาพ
5. โมเดลสามารถทำนายความเสี่ยงการสอบตกได้
Random Forest และ Logistic Regression ให้ผลลัพธ์ในการทำนายที่ดีและสามารถใช้ระบุนักเรียนกลุ่มเสี่ยงได้ล่วงหน้า


# 7. Action / Recommendation
ระยะสั้น
•	จัดทำรายชื่อนักเรียนกลุ่มเสี่ยงจากผลการทำนาย
•	ให้ครูที่ปรึกษาติดตามนักเรียนเป็นรายบุคคล
•	จัดติวเสริมสำหรับนักเรียนที่มีคะแนนคาดการณ์ต่ำ
ระยะกลาง
•	ส่งเสริมให้นักเรียนเข้าร่วม Test Preparation Course
•	พัฒนากิจกรรมเสริมทักษะด้านคณิตศาสตร์ การอ่าน และการเขียน
ระยะยาว
•	นำระบบทำนายผลการเรียนไปใช้กับข้อมูลจริงของโรงเรียน
•	สร้าง Dashboard สำหรับติดตามนักเรียนกลุ่มเสี่ยงแบบ Real-Time
•	พัฒนาระบบแจ้งเตือนอัตโนมัติให้ครูและผู้ปกครองเมื่อนักเรียนมีแนวโน้มสอบตก
Expected Impact
•	ลดอัตราการสอบตกของนักเรียน
•	เพิ่มคะแนนเฉลี่ยโดยรวมของโรงเรียน
•	ช่วยให้ครูสามารถเข้าช่วยเหลือนักเรียนได้ตั้งแต่ระยะเริ่มต้น
•	สนับสนุนการตัดสินใจบนพื้นฐานข้อมูล (Data-Driven Education) ได้อย่างมีประสิทธิภาพมากขึ้น

# 8. Key Findings / สรุปผลการวิเคราะห์ข้อมูล
จากการวิเคราะห์ข้อมูลผ่านกราฟต่างๆ สามารถสรุปความสัมพันธ์ของตัวแปรที่สำคัญได้ดังนี้:
8.1 ภาพรวมความสัมพันธ์ของตัวแปร (Correlation Matrix)
# <img width="350" height="387" alt="image" src="https://github.com/user-attachments/assets/73e5350b-9d64-46b8-ab32-46c0507d2322" />
จากกราฟ Heatmap แสดงให้เห็นถึงความสัมพันธ์ระหว่างคะแนน Math, Reading และ Writing โดยพบว่า:
8.1.1. Reading และ Writing (0.95): มีความสัมพันธ์เชิงบวกสูงมาก แสดงว่านักเรียนที่มีคะแนนการอ่านสูง มักจะมีคะแนนการเขียนสูงตามไปด้วย
8.1.2. Math และ Reading (0.82): มีความสัมพันธ์เชิงบวกในระดับสูง แสดงว่านักเรียนที่มีทักษะด้านคณิตศาสตร์ดี มักมีผลการอ่านที่ดีเช่นกัน
8.1.3 Math และ Writing (0.80): มีความสัมพันธ์เชิงบวกในระดับสูง แสดงให้เห็นว่าผู้เรียนที่ทำคะแนนคณิตศาสตร์ได้ดี มักมีแนวโน้มทำคะแนนการเขียนได้ดีด้วย
8.1.4 Reading เป็นตัวแปรที่มีความสัมพันธ์กับ Writing สูงที่สุด เมื่อเทียบกับตัวแปรอื่น ๆ สะท้อนให้เห็นว่าทักษะการอ่านและการเขียนมีความเชื่อมโยงกันอย่างใกล้ชิด
# 2 ระดับการศึกษาของผู้ปกครอง (parental level of education)
<img width="462" height="376" alt="image" src="https://github.com/user-attachments/assets/42b468cf-c8fc-4ec6-b1c6-46f5190c260d" />#
# คำอธิบาย: เมื่อเปรียบเทียบระดับการศึกษาของผู้ปกครอง พบว่ากลุ่มนักเรียนที่ผู้ปกครองจบระดับ Bachelor's degree (ปริญญาตรี) และ Master's degree (ปริญญาโท) มีสัดส่วนการสอบผ่านสูงที่สุด (71.19% และ 69.49% ตามลำดับ) รองลงมาคือกลุ่ม Some college (63.72%) และ Associate's degree (60.81%) ในขณะที่กลุ่มผู้ปกครองจบระดับ High school มีสัดส่วนการสอบผ่านต่ำที่สุด (51.02%)

# 3 คะแนนเฉลี่ยทั้ง 3 วิชาแยกตามสิทธิ์อาหารกลางวัน (Average Scores by Lunch Type)
<img width="548" height="374" alt="image" src="https://github.com/user-attachments/assets/4b65b1f6-450b-4c59-b43b-cd3fc5d5aad0" />
เมื่อเปรียบเทียบคะแนนเฉลี่ยทั้ง 3 รายวิชา พบว่ากลุ่ม Standard มีคะแนนเฉลี่ยสูงกว่ากลุ่ม Free/Reduced ในทุกวิชาอย่างชัดเจน โดยเฉพาะวิชาคณิตศาสตร์ (Math) ที่มีช่องว่างคะแนนห่างกันมากที่สุด (ประมาณ 11 คะแนน) รองลงมาคือวิชาการเขียน (Writing) และวิชาการอ่าน (Reading) ตามลำดับ
