# grep

* คำสั่ง `grep` มาจากคำว่า `global regular expression print` ใช้สำหรับการประมวลผลข้อความ และแสดงผลลัพธ์ของการประมวลผลออกจากจอภาพ โดยแสดงผลลัพธ์ที่ตรง (match) กับรูปแบบที่ได้ค้นหา (specified pattern) เช่น ค้นหาข้อความจากไฟล์ข้อมูล และค้นหาข้อมูลจากผลลัพธ์ที่ส่งต่อมาจากคำสั่งอื่น 
* ดังนั้น คำสั่ง `grep` จึงสามารถนำไปใช้งานร่วมกับคำสั่งอื่น หรือเรียกว่า `pipe (|)` ทำให้การค้นหาข้อมูลมีประสิทธิภาพมากยิ่งขึ้น

## การค้นหาข้อมูลด้วยคำสั่ง `grep`

ตัวอย่างการค้นหาข้อมูลด้วยคำสั่ง `grep` สามารถทำได้ดังต่ออย่างต่อไปนี้

### การแสดงข้อมูลที่อยู่ในไฟล์

* หากต้องการแสดงข้อมูลทั้งหมดที่อยู่ในไฟล์สามารถทำได้โดยคำสั่งต่อไปนี้
```
$ grep '' IoTtweetRPi/IoTtweet.py 
import requests
import time

def WriteDashboard(_userid,_key,_slot0,_slot1,_slot2,_slot3,_tw,_twpb):

    #Input data
        userid = _userid
        key = _key
        slot0 = _slot0
        slot1 = _slot1
        slot2 = _slot2
        slot3 = _slot3
        tw = _tw
        twpb = _twpb

        #Merge data
        payload = {'userid':userid, 'key':key, 'slot0':slot0,'slot1':slot1,'slot2':slot2,'slot3':slot3,'tw':tw,'twpb':twpb}

        #Send to IoTtweet 
        r = requests.get('http://api.iottweet.com',params=payload)
        response = r.text
        
        #Display response from IoTtweet server
        return response

def getversion():
    #Get version of IoTtweet.py
        return '0.1'  
```

* จากตัวอย่างข้างต้นคำสั่ง `grep '' IoTtweetRPi/IoTtweet.py` จะมีผลลัพธ์ที่เหมือนกับคำสั่ง `cat IoTtweetRPi/IoTtweet.py`
* หากต้องการแสดงหมายเลขกำกับในแต่ละบรรทัดสามารถใช้ตัวเลือก `n` ซึ่งคำสั่งแสดงดังต่อไปนี้
```
$ grep -n '' IoTtweetRPi/IoTtweet.py 
1:import requests
2:import time
3:
4:def WriteDashboard(_userid,_key,_slot0,_slot1,_slot2,_slot3,_tw,_twpb):
5:
6:    #Input data
7:        userid = _userid
8:        key = _key
9:        slot0 = _slot0
10:        slot1 = _slot1
11:        slot2 = _slot2
12:        slot3 = _slot3
13:        tw = _tw
14:        twpb = _twpb
15:
16:        #Merge data
17:        payload = {'userid':userid, 'key':key, 'slot0':slot0,'slot1':slot1,'slot2':slot2,'slot3':slot3,'tw':tw,'twpb':twpb}
18:
19:        #Send to IoTtweet 
20:        r = requests.get('http://api.iottweet.com',params=payload)
21:        response = r.text
22:        
23:        #Display response from IoTtweet server
24:        return response
25:
26:def getversion():
27:    #Get version of IoTtweet.py
28:        return '0.1'
```

### การค้นหาข้อมูลจากไฟล์

* ตัวอย่างนี้แสดงวิธีการค้นหาข้อมูลจากไฟล์ โดยไฟล์ที่ต้องการค้นหานั้นสามารถเป็นได้ทั้ง เท็กไฟล์ (txt) หรือไฟล์โปรแกรมต่าง ๆ เช่น html, py และ c 
* เริ่มต้นด้วยการแสดงโครงสร้างของไฟล์และไดเรกทอรีด้วยคำสั่ง `tree`
```
$ tree
.
├── bk
│   └── IoTtweetRPi
│       ├── IoTtweet.py
│       ├── README.md
│       ├── simple_read_cpu_temp.py
│       └── WriteDashboard.py
├── encode-decode.py
└── IoTtweetRPi
    ├── IoTtweet.py
    ├── README.md
    ├── simple_read_cpu_temp.py
    └── WriteDashboard.py

3 directories, 9 files
```

* จากตัวอย่างข้างต้น ได้เลือกทดสอบค้นหาข้อมูลที่อยู่ในไฟล์ `IoTtweetRPi/IoTtweet.py` โดยใช้คำสั่ง `cat` เพื่อแสดงข้อมูลที่อยู่ในไฟล์ ดังตัวอย่างต่อไปนี้
```
$ cat IoTtweetRPi/IoTtweet.py 
import requests
import time

def WriteDashboard(_userid,_key,_slot0,_slot1,_slot2,_slot3,_tw,_twpb):

    #Input data
        userid = _userid
        key = _key
        slot0 = _slot0
        slot1 = _slot1
        slot2 = _slot2
        slot3 = _slot3
        tw = _tw
        twpb = _twpb

        #Merge data
        payload = {'userid':userid, 'key':key, 'slot0':slot0,'slot1':slot1,'slot2':slot2,'slot3':slot3,'tw':tw,'twpb':twpb}

        #Send to IoTtweet 
        r = requests.get('http://api.iottweet.com',params=payload)
        response = r.text
        
        #Display response from IoTtweet server
        return response

def getversion():
    #Get version of IoTtweet.py
        return '0.1' 
```

* จากตัวอย่างข้างต้น เป็นการค้นหาข้อมูลจากไฟล์ของโปรแกรมไพธอน (Python) ซึ่งการสร้างฟังก์ชัน (Function) ในโปรแกรมไพธอนนั้น จะใช้คำสั่ง `def` หรือย่อมาจากคำว่า `definition` ดังนั้น สามารถใช้คำสั่งในการค้นหาฟังก์ชัน หรือ `def` จากไฟล์โปรแกรมไพธอนดังนี้
```
$ grep 'def' IoTtweetRPi/IoTtweet.py 
def WriteDashboard(_userid,_key,_slot0,_slot1,_slot2,_slot3,_tw,_twpb):
def getversion():
```
* จากคำสั่งโปรแกรมจะค้นหาคำว่า `def` และแสดงออกมาทางจอภาพ โดยผลลัพธ์ที่ได้คือมีจำนวนทั้งสิ้น 2 ฟังก์ชัน ประกอบด้วยฟังก์ชัน WriteDashboard และ getversion


### การค้นหาข้อมูลจากไฟล์ และแสดงหมายเลขของบรรทัดที่ค้นเจอ
* สามารถทำได้ด้วยการเพิ่มตัวเลือก `-n` หรือ `--line-number` คำสั่งดังต่อไปนี้
```
$ grep -n def IoTtweetRPi/IoTtweet.py 
4:def WriteDashboard(_userid,_key,_slot0,_slot1,_slot2,_slot3,_tw,_twpb):
26:def getversion():
```
* จากผลลัพธ์ข้างต้น แสดงให้เห็นว่าสามารถค้นพบคำว่า `def` ที่บรรทัดที่ 4 และ 26

### แสดงจำนวนที่พบ (match)
* คำสั่ง `grep` สามารถแสดงจำนวนของคำที่พบ โดยใช้ตัวเลือก `-c` หรือ `--count` ดังคำสั่งต่อไปนี้
```
$ grep -c def IoTtweetRPi/IoTtweet.py
2
```
* จากตัวอย่าง ระบบจะแสดงหมายเลข `2` นั่นแสดงว่าค้นพบคำว่า `def` จำนวน 2 ตำแหน่ง

### การค้นหาข้อมูลร่วมกับเครื่องหมาย `wildcard`
* คำสั่ง `grep` อนุญาตให้ค้นหาข้อมูลร่วมกับเครื่องหมาย `wildcard` เช่นเครื่องหมาย `asterisk (*)` และ `question mask (?)` จึงทำให้การค้นหาข้อมูลมีความถูกต้องแม่นยำมากขึ้น
* ขั้นตอนแรก ทดสอบด้วยการค้นหาคำว่า `slot`






# Pipe (`|`)