## การเขียนโปรแกรม bash script เพื่อสำรองไฟล์ข้อมูล

ตัวอย่างต่อไปนี้เป็นการเขียนโปรแกรม `bash script` เพื่อทำการสำรองข้อมูล (Backup) บนระบบ Linux โดยตัวอย่างจะทำการ Backup ข้อมูลด้วยวิธีการเลือกโฟลเดอร์ที่ต้องการและทำการบีบอัด (Compress) เพื่อให้ได้ไฟล์ `.zip` หรือ `.tar.gz` และทำการคัดลอก (Copy) ไปไว้ยังโฟลเดอร์อื่น ๆ ที่ต้องการ

* เริ่มต้นด้วยการกำหนดรูปแบบ (Format) ของไฟล์ที่จะ Backup ในตัวอย่างจะกำหนดให้ชื่อไฟล์มีรูปแบบดังต่อไปนี้
```
08-11-18--02-11-1533928289_backup_directory.tar.gz
```
* จากตัวอย่างสามารถเขียน bash script ได้ดังนี้
```
$ dt=$(date +"%m-%d-%y--%H-%M-%s")
```
คือการกำหนดรูปแบบของวันที่ผลลัพธ์ที่ได้คือ `08-11-18--02-11-1533928289` ซึ่งจะแสดงเป็น `เดือน-วัน-ปี-ชั่วโมง-นาที-วินาที`  
* จากนั้นกำหนดตัวแปรชื่อ `fn` โดย `fn` ย่อมาจาก `filename` ดังตัวอย่างต่อไปนี้
```
$ fn="_backup_directory.tar.gz"
```
* ต่อจากนั้นกำหนดตัวแปรชื่อ `compress_fn` เอาไว้เก็บข้อมูล ดังนี้
```
$ compress_fn=$dt$fn
```
หากต้องการแสดงข้อมูลของตัวแปร `compress_fn` สามารถทำได้โดย
```
$ echo $compress_fn
```
ผลลัพธ์ที่ได้คือ
08-11-18--02-11-1533928289_backup_directory.tar.gz

* ขั้นตอนต่อไปคือการบีบอัดไฟล์ (Compress) โดยใช้คำสั่ง `tar` วิธีการบีบอัดไฟล์ แสดงดังตัวอย่างต่อไปนี้
```
$ tar -cvzf $compress_fn /var/www/html/php/
```
โดยที่โปรแกรม `tar` จะบีบอัดไฟล์จาก `/var/www/html/php/` เป็นไฟล์ชื่อ `08-11-18--02-11-1533928289_backup_directory.tar.gz` ผลลัพธ์ที่ได้จากการบีบอีก แสดงดังนี้
```
tar: Removing leading `/' from member names
/var/www/html/php/
/var/www/html/php/style/
/var/www/html/php/style/styles.css
/var/www/html/php/commandline.php
/var/www/html/php/readfile.php
/var/www/html/php/text.log
```
* ต่อไปทำการส่งไฟล์ไปเก็บยังโฟลเดอร์ หรือเครื่อง Server ที่ต้องการ โดยใช้คำสั่ง `rsync` ดังนี้
```
$ rsync -avz $compress_fn /var/www/bkdir/
```
จากตัวอย่างคัดลอกไฟล์ไปไว้ที่โฟลเดอร์ `/var/www/bkdir/` ผลลัพธ์ของการย้ายไฟล์โดยวิธี `rsync` แสดงดังต่อไปนี้

```
sending incremental file list
08-11-18--02-11-1533928289_backup_directory.tar.gz

sent 1,127 bytes  received 35 bytes  2,324.00 bytes/sec
total size is 1,017  speedup is 0.88
```

* ขั้นตอนสุดท้าย ทำการลบไฟล์ `08-11-18--02-11-1533928289_backup_directory.tar.gz` ที่อยู่ในโฟลเดอร์ปัจจุบันทิ้ง จะยังคงเหลือไฟล์ Backup ไว้เฉพาะในโฟลเดอร์ `/var/www/bkdir/` เท่านั้น โดยใช้คำสั่งดังต่อไปนี้
```
$ rm $compress_fn
```

* การใช้คำสั่ง `rsync` จะสามารถทำการ sync ข้อมูลผ่านเครือข่ายไปยังเครื่อง Server หรือเครื่องอื่นๆ ที่เราสามารถเข้าถึงได้ ตัวอย่างเช่น
```
$ rsync -avz $compress_fn cocobot@195.168.1.55:/var/www/bkdir/
```
นั่นหมายถึงทำการ `sync` ไปยังเครื่อง `195.168.1.55` โดยนำไปเก็บไว้ใน Username ของ `cocobot` และเก็บไว้ในโฟลเดอร์ '/var/www/bkdir/`
