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


# Pipe (`|`)

* `pipe (|)` เป็นคำสั่งในลินุกซ์ที่อนุญาตให้ใช้คำสั่งลินุกซ์ร่วมกันมากกว่า 1 คำสั่ง ตัวอย่างเช่น
```
$ cat IoTtweetRPi/IoTtweet.py | grep 'def'
```
จากตัวอย่างข้างต้น สามารถอธิบายได้ดังนี้
* `cat IoTtweetRPi/IoTtweet.py` คือคำสั่งที่แสดงข้อมูลทั้งหมดที่อยู่ในไฟล์ `IoTtweetRPi/IoTtweet.py`
* เครื่องหมาย `|` หรือ `pipe` ทำหน้าที่เชื่อมหรือส่งต่อผลลัพธ์ที่ได้จากคำสั่งแรก และส่งไปเป็นอินพุท (input) ของคำสั่งต่อไป 
* `grep 'def'` เป็นคำสั่งในการค้นหาคำว่า `def` โดยค้นหาจากผลลัพธ์ที่ได้จากคำสั่งแรก ซึ่งก็คือ `cat IoTtweetRPi/IoTtweet.py`

ผลลัพธ์ที่ได้แสดงดังต่อไปนี้
```
$ cat IoTtweetRPi/IoTtweet.py | grep 'def'
def WriteDashboard(_userid,_key,_slot0,_slot1,_slot2,_slot3,_tw,_twpb):
def getversion():
```
* หากต้องการที่จะเรียงลำดับ (sort) ผลลัพธ์ที่ได้ สามารถทำได้โดยใช้คำสั่งดังต่อไปนี้
```
$ cat IoTtweetRPi/IoTtweet.py | grep 'def' | sort
def getversion():
def WriteDashboard(_userid,_key,_slot0,_slot1,_slot2,_slot3,_tw,_twpb):
```
* จากตัวอย่างแสดงให้เห็นว่าผลลัพธ์ที่ได้จากคำสั่งที่ 1 จะถูกต้องส่งไปยังคำสั่งที่สองด้วยเครื่องหมาย `|` และคำสั่งที่สองก็จะถูกส่งต่อไปยังคำสั่งถัดไป 