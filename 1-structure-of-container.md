# 1. โครงสร้างของคอนเทนเนอร์เบื้องต้น
คอนเทนเนอร์คือกลุ่มของลินุกซ์โพรเซสที่ประมวลผลภายใต้สภาพแวดล้อมที่ถูกจัดการให้โพรเซสเหล่านั้นมองเห็นทรัพยากร
และเข้าถึงทรัพยากรเสมือนกับโพรเซสกำลังประมวลผลอยู่บนเครื่องคอมพิวเตอร์เสมือนที่แยกจากกลุ่มของโพรเซสที่ประมวลผลอยู่บนเครื่องจริง
และจากกลุ่มของโพรเซสที่ประมวลผลอยู่บนคอนเทนเนอร์อื่น   

เทคโนโลยีพื้นฐานของระบบลินุกซ์ที่ใช้สร้างคอนเทนเนอร์มีสามเทคโนโลยีหลัก ได้แก่
1. Namespace. ผู้อ่านสามารถศึกษาสไลด์เกี่ยวกับ linux namespace ได้ที่
[สไลด์ Namespace](https://github.com/kasidit/container-study/blob/master/namespace.pdf) <br>
ชมวิดีโอ <a href="https://youtu.be/jRzMWKj7X6g">คำบรรยาย ตอน 1/5</a> 
2. Cgroups. ผู้อ่านสามารถศึกษาสไลด์เกี่ยวกับ linux cgroups ได้ที่ 
[สไลด์ cgroups](https://github.com/kasidit/container-study/blob/master/cgroups.pdf) <br>
ชมวิดีโอ <a href="https://youtu.be/41A1fpiTW8M">คำบรรยาย ตอน 2/5</a> 
3. Copy on Write (CoW) Image. ผู้อ่านสามารถศึกษาสไลด์เกี่ยวกับ CoW อิมเมจ ได้ที่ 
[สไลด์ Copy on Write Image](https://github.com/kasidit/container-study/blob/master/copy-on-write.pdf) <br>
ชมวิดีโอ <a href="https://youtu.be/bbVp832DGDc">คำบรรยาย ตอน 3/5</a>  

ซอฟต์แวร์ docker ใช้เทคโนโลยีเหล่านี้สร้างคอนเทนเนอร์บนระบบลิกนุกซ์ และสร้างแพลตฟอร์มสำหรับการพัฒนาและส่งมอบซอฟต์แวร์ที่สะดวกต่อการใช้งาน ผู้อ่านสามารถศึกษาสไลด์เกี่ยวกับโครงสร้างของซอฟต์แวร์ docker ได้ที่
[สไลด์ The structure of docker software](https://github.com/kasidit/container-study/blob/master/docker-structure.pdf) และ ชมวิดีโอ <a href="https://youtu.be/NQK67oCavtE">คำบรรยาย ตอน 4/5</a>

ในอันดับถัดไป ผู้อ่านสามารถศึกษาเพิ่มเติมเกี่ยวกับคอนเทนเนอร์ได้ที่
เว็บไซต์ <a href="https://iximiuz.com/en/posts/container-learning-path/?z=100">Learning Container from Bottom Up</a>

นอกจากนั้น ผู้อ่านสามารถทดลองสร้าง toy คอนเทนเนอร์ได้ด้วยตนเองโดยศึกษา <a href="https://github.com/kasidit/container-study/wiki/2.-%E0%B8%97%E0%B8%94%E0%B8%A5%E0%B8%AD%E0%B8%87%E0%B8%AA%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%87%E0%B8%84%E0%B8%AD%E0%B8%99%E0%B9%80%E0%B8%97%E0%B8%99%E0%B9%80%E0%B8%99%E0%B8%AD%E0%B8%A3%E0%B9%8C%E0%B8%94%E0%B9%89%E0%B8%A7%E0%B8%A2%E0%B8%95%E0%B8%99%E0%B9%80%E0%B8%AD%E0%B8%87">Tutorial นี้</a>