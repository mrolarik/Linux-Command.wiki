คำสั่งพื้นฐานที่ใช้ตรวจสอบไฟล์ในระบบปฏิบัติการลินุกซ์ และผู้ใช้งานจะต้องใช้เป็นประจำ ได้แก่ `pwd, cd และ ls` 

# pwd
* `pwd` เป็นคำสั่งเพื่อใช้สำหรับแสดงที่อยู่ (path) ของไดเรกทอรีปัจจุบัน (current directory) หรือไดเรกทอรีที่ทำงานอยู่ (working directory) 
* คำสั่ง `pwd` แสดงดังตัวอย่างต่อไปนี้

```
$ pwd
/home/mrolarik/Desktop/SmartFarm/program
```
* ผลลัพธ์จากคำสั่ง `pwd` ข้างต้น แสดงให้เห็นถึงที่อยู่ (path) ของไดเรกทอรีปัจุบันว่าอยู่ที่ใด ซึ่งจากตัวอย่างไดเรกทอรีปัจจุบันคือ `program` ซึ่งอยู่ที่ `/home/mrolarik/Desktop/SmartFarm`
* หากต้องการที่จะเปลี่ยนที่อยู่จากไดเรกทอรีปัจจุบันไปที่ไดเรกทอรีอื่นสามารถใช้คำสั่ง `cd` เข้ามาช่วยในการเปลี่ยนตำแหน่งที่อยู่


# cd & ls

* `cd` เป็นคำสั่งที่ใช้เพื่อเปลี่ยนตำแหน่งของไดเรกทอรี (change directory) 
* `ls` เป็นคำสั่งเพื่อดูรายชื่อของไฟล์และไดเรกทอรี

* ในการทดสอบสามารถทำได้โดยเปิดเทอร์มินัล (terminal) หากเป็นลินุกซ์ `ubuntu` สามารถใช้คีย์ `ctrl+alt+t` เพื่อเปิดเทอมินัล แต่เมื่อเปิดเทอร์มินัลระบบจะทำงานอยู่ที่โฮมไดเรกทอรี (home directory) สามารถตรวจสอบได้โดยพิมพ์คำสั่ง `pwd`
```
$ pwd
/home/mrolarik
```

* จากตัวอย่างโฮมไดเรกทอรีคือ `/home/mrolarik` ซึ่ง `mrolarik` คือชื่อของผู้ใช้ (user) ที่ล็อกอินเข้าสู่ระบบ ดังนั้น หากใช้ชื่ออื่นล็อกอินเข้าสู่ระบบชื่อโฮมไดเรกทอรีก็จะเปลี่ยนไปตามชื่อผู้ใช้
* ดังนั้น หากต้องการดูข้อมูลไฟล์และไดเรกทอรีที่อยู่ในโฮมไดเรกทอรีสามารถใช้คำสั่ง `ls` เพื่อตรวจสอบ แสดงดังตัวอย่างต่อไปนี้
```
$ ls
cache                             opencv
caffe                             opencv-2.4.11
Desktop                           OpenFace
Documents                         Pictures
Downloads                         Public
Dropbox                           pyaudio
examples.desktop                  scikit-image
knn.ods_0.ods                     scikit_learn_data
leptonica-1.73                    seaborn-data
leptonica-1.73.tar.gz             sketchbook
MSu-WIN_ENT_10_64BIT_English.ISO  sys
Music                             Templates
node_modules                      tensorflow
nodesource_setup.sh               Videos
nvvp_workspace                    VirtualBox VMs
olarik-vm                         xampp-linux-x64-5.6.20-0-installer.run
```

* จากตัวอย่างข้างต้น แสดงให้เห็นถึงไฟล์และไดเรกทอรีทั้งหมดที่อยู่ในโฮมไดเรกทอรี
* จากนั้นหากต้องการที่จะเข้าไปยังไดเรกทอรี `Desktop` สามารถทำได้โดยใช้คำสั่ง `cd` ตัวอย่างแสดงดังต่อไปนี้
```
mrolarik@olarik:~$ cd Desktop
mrolarik@olarik:~/Desktop$ 
```

* จากตัวอย่างข้างต้นให้สังเกตข้อมูลที่แสดงในเทอมินัลจะมีข้อความดังนี้ `mrolarik@olarik:~$` ข้อความดังกล่าวหมายถึง ขณะนี้ผู้ใช้ระบบคือ `mrolarik` และเครื่องที่ใช้อยู่ปัจจุบันคือ `olarik` เมื่อใช้คำสั่ง `cd Desktop` แล้วข้อความที่แสดงในเทอมินัลจะเปลี่ยนไปเป็น `mrolarik@olarik:~/Desktop$` นั่นหมายถึงได้เปลี่ยนที่อยู่ไปเป็น `Desktop` และขณะนี้ทำงานอยู่ในไดเรกทอรี `Desktop` 
* จากนั้นใช้คำสั่ง `ls -la` เพื่อตรวจสอบดูไดเรกทอรี
```
$ ls -la
total 1122920
drwxr-xr-x 29 mrolarik mrolarik       4096 Sep 11 00:04 .
drwxr-xr-x 76 mrolarik mrolarik       4096 Sep 10 22:57 ..
-rw-rw-r--  1 mrolarik mrolarik     106916 Apr 26 23:45 30738332_2112123532339908_3166081053049285317_n.jpg
-rw-rw-r--  1 mrolarik mrolarik     381207 Sep 11 00:04 adobe-premier-cc.png
drwxrwxr-x  2 mrolarik mrolarik       4096 Feb 15  2018 bluetooth-py
-rw-rw-r--  1 mrolarik mrolarik    7431556 Apr  5 23:11 chap-150718042840-lva1-app6892.pdf
drwxrwxr-x  8 mrolarik mrolarik       4096 Mar 21 01:23 code-face-verify
-rw-rw-r--  1 mrolarik mrolarik    3685861 Apr  9 23:17 Content-based-image-retrieval-using-deep-learning-process.pdf
drwxrwxr-x  8 mrolarik mrolarik       4096 Jul 13 18:08 course-syllabus-backup
drwxr-xr-x  2 root     root           4096 Feb 26  2018 data
drwxrwxr-x  3 mrolarik mrolarik       4096 Feb 26  2018 deep-anpr-master
drwxrwxr-x  3 mrolarik mrolarik       4096 Mar  6  2018 deep-learning-models-0.1
-rw-rw-r--  1 mrolarik mrolarik    3709358 Jul  7 11:34 deep-learning-Stellan
drwxrwxr-x 16 mrolarik mrolarik       4096 Aug 22 00:35 image-github
drwxrwxr-x  2 mrolarik mrolarik      20480 Apr  7 23:50 image-pattern
drwxrwxr-x  5 mrolarik mrolarik       4096 Aug 17 20:00 SmartFarm
drwxrwxr-x  2 mrolarik mrolarik       4096 Aug 11 01:23 Thesis-pdf
...
```

* จากตัวอย่างข้างต้น คำสั่ง `ls -la` จะแสดง `permission` ของไฟล์และไดเรกทอรี โดยสังเกตที่ `permission` เช่น `drwxrwxr-x` หากมีตัวอักษร `d` ปรากฎด้านหน้าดังตัวอย่าง `drwxrwxr-x` แสดงว่าเป็นไดเรกทอรี แต่หากไม่มีเช่น `-rw-rw-r--` แสดงว่าเป็นไฟล์
* จากตัวอย่างข้างต้น เมื่อสังเกตที่ข้อมูล `drwxrwxr-x  5 mrolarik mrolarik       4096 Aug 17 20:00 SmartFarm` ซึ่งเป็นไดเรกทอรี ดังนั้น สามารถที่จะเข้าไปยังไดเรกทอรีเพื่อดูข้อมูลภายในไดเรกทอรีนี้ได้ (ข้อมูลที่แสดงข้างต้นจะแตกต่างกันไป ขึ้นอยู่กับข้อมูลที่อยู่ในเครื่องที่ใช้ทดสอบ)
* สามารถเข้าไปยังไดเรกทอรี `SmartFarm` ได้โดยพิมพ์คำสั่งดังต่อไปนี้
```
mrolarik@olarik:~/Desktop$ cd SmartFarm/
mrolarik@olarik:~/Desktop/SmartFarm$
```

* เมื่อเข้าไปยังไดเรกทอรี `SmartFarm` เทอมินัลจะเปลี่ยนเป็น `mrolarik@olarik:~/Desktop/SmartFarm$` นั่นแสดงว่าตอนนี้อยู่ที่ไดเรกทอรี `/Desktop/SmartFarm` เป็นที่เรียบร้อย
* หากต้องการที่จะออกจากไดเรกทอรี `SmartFarm` เพื่อกลับไปยังไดเรกทอรี `Desktop` สามารถทำได้โดยพิมพ์คำสั่ง `cd ..`
```
mrolarik@olarik:~/Desktop/SmartFarm$ cd ..
mrolarik@olarik:~/Desktop$
```
* แต่หากต้องการที่จะกลับไปยังโฮมไดเรกทอรีสามารถทำได้โดยพิมพ์คำสั่ง `cd` แสดงดังตัวอย่างต่อไปนี้
```
mrolarik@olarik:~/Desktop$ cd
mrolarik@olarik:~$ 
```
* ดังนั้น หากผู้ใช้เข้าไปยังไดเรกทอรีที่ลึกเข้าไปหลายระดับ และต้องการที่จะกลับไปยังโฮมไดเรกทอรีสามารถทำคำสั่ง `cd` เพื่อให้ออกจากไดเรกทอรึเพื่อกลับไปยังโฮมไดเรกทอรีอย่างรวดเร็ว
* ในกรณีที่ผู้ใช้รู้ตำแหน่งของไดเรกทอรีปลายทางอยู่แล้ว ผู้ใช้สามารถใช้คำสั่ง `cd` และระบุไดเรกทอรีปลายทางได้ทันที แสดงดังตัวอย่างต่อไปนี้
```
mrolarik@olarik:~$ cd Desktop/SmartFarm/
mrolarik@olarik:~/Desktop/SmartFarm$ 
```

* จากตัวอย่างผู้ใช้สามารถพิมพ์คำสั่ง `cd` และตามด้วยไดเรกทอรีปลายทาง ซึ่งได้แก่ `Desktop/SmartFarm` ในกรณีนี้ผู้ใช้สามารถพิมพ์ `Des` แล้วตามด้วยการกดปุ่ม `tab` ซึ่งหากมีไดเรกทีรีที่ขึ้นต้นด้วย `Des` เช่น `Desktop` ระบบจะป้อนข้อมูลให้โดยอัตโนมัติ โดยที่ผู้ใช้ไม่จำเป็นต้องพิมพ์ให้ครบทั้งชื่อของไดเรกทอรี แต่หากมีไดเรกทอรีที่มีชื่อขึ้นต้นด้วย `Des` อยู่หลายตัว ดังนั้น เมื่อพิมพ์ `Des` และกดปุ่ม `tab` จำนวน 1 ครั้ง ระบบจะเติมให้เป็น `Desk` และหากกดปุ่ม `tab` อีก 2 ครั้ง ระบบจะแสดงรายชื่อของไดเรกทอรีนั้นมาให้ดู ดังตัวอย่างต่อไปนี้
```
$ cd Desk
Desk/    Desktop/ 
```

* จากตัวอย่างแสดงให้เห็นว่าในไดเรกทอรีปัจจุบันประกอบด้วยไดเรกทอรีที่ขึ้นต้นด้วย `Desk` อยู่จำนวน 2 ไดเรกทอรีคือ `Desk` และ `Desktop` หากผู้ใช้ต้องการที่จะเข้าไปยังไดเรกทอรี `Desktop` ผู้ใช้สามารถพิมพ์ตัวอักษร `t` และกดปุ่ม `tab`อีกครั้งเพื่อให้ระบบป้อนข้อมูล `Desktop` ให้โดยอัตโนมัติ แสดงดังตัวอย่างต่อไปนี้
```
mrolarik@olarik:~$ cd Desk
Desk/    Desktop/ 
mrolarik@olarik:~$ cd Desktop/
mrolarik@olarik:~/Desktop$
```

 













## รายละเอียดเพิ่มเติม
* https://www.tecmint.com/cd-command-in-linux/