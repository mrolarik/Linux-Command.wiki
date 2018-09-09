* `rsync` (remote sync) เป็นคำสั่งที่ใช้สำหรับการคัดลอกข้อมูล (copy) และทำให้ข้อมูลตรงกัน (synchronize: sync) ข้อมูลนั้นเป็นได้ทั้งไฟล์และไดเรกทอรี ซึ่งสามารถ `copy` และ `sync` ข้อมูลจากที่หนึ่งไปยังอีกที่หนึ่งในเครื่องเดียวกัน (Local system) หรือไปยังเครื่องอื่น ๆ ผ่านเน็ตเวิร์ก (Remote system)
* `rsync` มีการทำงานที่รวดเร็วกว่า `scp` (secure copy) เนื่องจาก `rsync` ใช้ remote-update protocol ซึ่งอนุญาตให้ทำการย้ายไฟล์ (transfer) เฉพาะที่มีความแตกต่างกันเท่านั้น นั่นหมายความว่า `rsync` จะตรวจสอบไฟล์ต้นทางและปลายทาง หากไฟล์มีความเหมือนกันก็จะไม่ทำการย้ายข้อมูลในส่วนที่ตรงกัน แต่จะย้ายข้อมูลเฉพาะส่วนที่แตกต่างกันเท่านั้น 
* `rsync` ใช้แบนด์วิดธ์ (bandwith) ในการรับส่งข้อมูล (sending and receiving data)  ที่ต่ำเนื่องจากมีการบีบอัด (compress) ไฟล์ระหว่างการส่งไปยังปลายทาง และเมื่อถึงปลายทางจึงจะทำการยกเลิกการบีบอัดไฟล์ (decompress)

## คำสั่ง rsync

* เมื่อพิมพ์คำสั่ง `rsync` จะปรากฎหน้าจอดังต่อไปนี้
```
$ rsync
rsync  version 3.1.2  protocol version 31
Copyright (C) 1996-2015 by Andrew Tridgell, Wayne Davison, and others.
Web site: http://rsync.samba.org/
Capabilities:
    64-bit files, 64-bit inums, 64-bit timestamps, 64-bit long ints,
    socketpairs, hardlinks, symlinks, IPv6, batchfiles, inplace,
    append, ACLs, xattrs, iconv, symtimes, prealloc

rsync comes with ABSOLUTELY NO WARRANTY.  This is free software, and you
are welcome to redistribute it under certain conditions.  See the GNU
General Public Licence for details.

rsync is a file transfer program capable of efficient remote update
via a fast differencing algorithm.

Usage: rsync [OPTION]... SRC [SRC]... DEST
  or   rsync [OPTION]... SRC [SRC]... [USER@]HOST:DEST
  or   rsync [OPTION]... SRC [SRC]... [USER@]HOST::DEST
  or   rsync [OPTION]... SRC [SRC]... rsync://[USER@]HOST[:PORT]/DEST
  or   rsync [OPTION]... [USER@]HOST:SRC [DEST]
  or   rsync [OPTION]... [USER@]HOST::SRC [DEST]
  or   rsync [OPTION]... rsync://[USER@]HOST[:PORT]/SRC [DEST]
The ':' usages connect via remote shell, while '::' & 'rsync://' usages connect
to an rsync daemon, and require SRC or DEST to start with a module name.

Options
 -v, --verbose               increase verbosity
     --info=FLAGS            fine-grained informational verbosity
     --debug=FLAGS           fine-grained debug verbosity
     --msgs2stderr           special output handling for debugging
 -q, --quiet                 suppress non-error messages
     --no-motd               suppress daemon-mode MOTD (see manpage caveat)
 -c, --checksum              skip based on checksum, not mod-time & size
 -a, --archive               archive mode; equals -rlptgoD (no -H,-A,-X)
     --no-OPTION             turn off an implied OPTION (e.g. --no-D)
 -r, --recursive             recurse into directories
 -R, --relative              use relative path names
     --no-implied-dirs       don't send implied dirs with --relative
...
```

* คำสั่ง `rsync` มีตัวเลือกให้ใช้มากมาย แต่คำสั่งมีรูปแบบที่ตายตัวคือ
```
rsync [OPTION]... SRC [SRC]... DEST
```
โดย
* OPTION คือตัวเลือกของคำสั่ง `rsync` 
* SRC หมายถึง source คือข้อมูลที่จะคัดลอกจากต้นทาง
* DEST หมายถึง Destination คือที่อยู่ปลายทางที่จะใช้จัดเก็บข้อมูล

## ตัวอย่างการใช้คำสั่ง `rsync` เพื่อส่งข้อมูลจากเครื่องลูกข่ายไปยังเครื่องแม่ข่าย
* ตัวอย่างต่อไปนี้จะทดสอบการส่งข้อมูลจากเครื่องลูกข่าย (client) ไปยังเครื่องแม่ข่าย (server) โดยใช้คำสั่ง `rsync`

### โครงสร้างไฟล์และไดเรกทอรีเครื่อง `client`
* แสดงโครงสร้างของไฟล์ในเครื่อง client ด้วยคำสั่ง `tree`
```
$ tree
.
├── IoTtweet
│   ├── IoTtweet.py
│   ├── README.md
│   ├── simple_read_cpu_temp.py
│   └── WriteDashboard.py
├── iottweet_cpu_temp.py
├── iottweet_lscpu.py
└── IoTtweet.py

1 directory, 7 files
```

### ที่อยู่ และโครงสร้างไฟล์และไดเรกทอรีเครื่อง `server`
* แสดงที่อยู่ของเครื่อง Server ที่ต้องการจะคัดลอกข้อมูลมาเก็บไว้ ด้วยคำสั่ง `pwd`
```
$ pwd
/home/ros/Desktop/linux_ws
```
* จากตัวอย่างต้องการเก็บข้อมูลไว้ที่ไดเรกทอรี `linux_ws` ซึ่งอยู่ในไดเรกทอรี `/home/ros/Desktop` ตามลำดับ และเมื่อดูโครงสร้างของไดเรกทอรี `linux_ws` พบว่าไม่มีทั้งไฟล์และไดเรกทอรี
```
$ tree
.

0 directories, 0 files
```
* ผลลัพธ์แสดงให้เห็นว่าในไดเรกทอรี `linux_ws` ไม่มีไฟล์หรือไดเรกทอรีใดปรากฎอยู่

### หมายเลข `ip address` ของเครื่อง `server`
* สำหรับการคัดลอกข้อมูลจากเครื่อง client ไปยังเครื่อง server จะต้องรู้หมายเลข `ip address` ของเครื่อง server เสียก่อน
* คำสั่งสำหรับการตรวจสอบหมายเลข `ip address` สามารถใช้คำสั่ง `ifconfig` โดยจะต้องเปิด `terminal` จากเครื่อง server และพิมพ์คำสั่งนี้เพื่อตรวจสอบ
```
$ ifconfig
enp0s3    Link encap:Ethernet  HWaddr 08:00:27:82:a5:b9  
          inet addr:192.168.1.55  Bcast:192.168.1.255  Mask:255.255.255.0
          inet6 addr: fe80::377c:ff5f:23d4:cd4c/64 Scope:Link
          UP BROADCAST RUNNING MULTICAST  MTU:1500  Metric:1
          RX packets:50663 errors:0 dropped:0 overruns:0 frame:0
          TX packets:17021 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:64776577 (64.7 MB)  TX bytes:1277059 (1.2 MB)

lo        Link encap:Local Loopback  
          inet addr:127.0.0.1  Mask:255.0.0.0
          inet6 addr: ::1/128 Scope:Host
          UP LOOPBACK RUNNING  MTU:65536  Metric:1
          RX packets:397 errors:0 dropped:0 overruns:0 frame:0
          TX packets:397 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:33518 (33.5 KB)  TX bytes:33518 (33.5 KB)
```
* จากตัวอย่างหมายเลข `ip address` ของเครื่อง server คือหมายเลข `192.168.1.55`


### การคัดลอกข้อมูลจาก `client` ไปยัง `server`
* ในกรณีนี้จะคัดลอกข้อมูลไปไว้ยังเครื่อง `server` โดยนำไปเก็บไว้ที่ตำแหน่ง `/home/ros/Desktop/linux_ws`
* โดยข้อมูลที่จะคัดลอกจากเครื่อง `client` คือข้อมูลที่อยู่ในไดเรกทอรี `IoTtweet` ซึ่งประกอบด้วย 4 ไฟล์ `IoTtweet.py, README.md, simple_read_cpu_temp.py และ WriteDashboard.py`
```
.
├── IoTtweet
│   ├── IoTtweet.py
│   ├── README.md
│   ├── simple_read_cpu_temp.py
│   └── WriteDashboard.py

1 directory, 4 files
```

* คำสั่ง `rsync` ที่ใช้ในการคัดลอกข้อมูล แสดงดังต่อไปนี้
```
$ rsync -v IoTtweet/* ros@192.168.1.55:Desktop/linux_ws/IoTtweetRPi
ros@192.168.1.55's password: 
created directory Desktop/linux_ws/IoTtweetRPi
IoTtweet.py
README.md
WriteDashboard.py
simple_read_cpu_temp.py

sent 2,688 bytes  received 143 bytes  1,132.40 bytes/sec
total size is 2,388  speedup is 0.84
```

จากคำสั่งข้างต้น สามารถอธิบายได้ดังนี้
* `rsync -v` หรือ `verbose` หมายถึงให้แสดงสถานะในการคัดลอกข้อมูล ระบบจึงแสดงให้เห็นชื่อไฟล์ที่คัดลอก และข้อมูลต่าง ๆ ที่จำเป็น
* `IoTtweet/*` หมายถึง คัดลอกข้อมูลทั้งหมด (*) ที่อยู่ในไดเรกทอรี `IoTtweet` 
* `ros@192.168.1.55` ซึ่ง `ros` หมายถึงชื่อของผู้ใช้ (user) ของเครื่องหมายเลข `192.168.1.55` ซึ่งเป็นเครื่อง server
* `:Desktop/linux_ws/IoTtweetRPi` หมายถึงให้คัดลอกไปไว้ในไดเรกทอรี `Desktop/linux_ws/IoTtweetRPi` ซึ่งไดเรกทอรีชื่อ `IoTtweetRPi` เป็นไดเรกทอรีที่สร้างขึ้นมาใหม่เพื่อเก็บข้อมูลที่คัดลอกมาจากเครื่อง client`

ดังนั้น เมื่อกดปุ่ม `enter` จะปรากฎข้อความดังต่อไปนี้
```
ros@192.168.1.55's password: 
```
จากข้อความดังกล่าวให้พิมพ์รหัสผ่านของเครื่อง `server` แล้วกดปุ่ม `enter` อีกครั้ง ระบบจึงจะคัดลอกข้อมูลแล้วส่งไปยังเครื่อง server

### ตรวจสอบไฟล์จากเครื่อง `server`

เมื่อคัดลอกข้อมูลด้วยคำสั่ง `rsync` จากนั้นสามารถตรวจสอบผลลัพธ์ก็คือไฟล์ที่ถูกส่งมาจากเครื่อง `client` ดังนี้
* จากตัวอย่าง ให้เข้าไปยังไดเรกทอรี `/home/ros/Desktop/linux_ws` ด้วยคำสั่ง `cd` จากนั้นตรวจสอบตำแหน่งปัจจุบันด้วยคำสั่ง `pwd`
```
$ cd /home/ros/Desktop/linux_ws
$ pwd
/home/ros/Desktop/linux_ws
```

* ต่อจากนั้นให้พิมพ์คำสั่ง `tree` เพื่อดูข้อมูล
```
$ tree
.
└── IoTtweetRPi
    ├── IoTtweet.py
    ├── README.md
    ├── simple_read_cpu_temp.py
    └── WriteDashboard.py

1 directory, 4 files
```

* จากผลลัพธ์ข้างต้น แสดงให้เห็นว่าไฟล์ทั้งหมด 4 ไฟล์ ถูกส่งมาจากเครื่อง `client` เป็นที่เรียบร้อย
* ดังนั้น ข้อมูลที่อยู่ในไดเรกทอรี `IoTtweet` จากเครื่อง client จะถูกคัดลอกไปยังเครื่อง server โดยเก็บไว้ในไดเรกทอรี `IoTtweetRPi` โดยอยู่ในตำแหน่ง `/home/ros/Desktop/linux_ws/IoTtweetRPi` ตามที่ได้กำหนดไว้ในคำสั่ง


## ตัวอย่างการใช้คำสั่ง rsync เพื่อส่งข้อมูลจากเครื่องแม่ข่ายไปยังเครื่องลูกข่าย

* ในกรณีที่จะคัดลอกข้อมูลจากเครื่องแม่ข่าย (server) ผู้ใช้งานจะต้องรู้ชื่อและตำแหน่งของไฟล์ที่แน่นอนเสียก่อน ดังนั้น ให้เปิด terminal ที่เครื่อง `server` และไปยังตำแหน่งของไฟล์ที่ต้องการคัดลอก
```
$ pwd
/home/ros/Desktop/linux_ws
```
* จากตัวอย่างข้างต้นใช้คำสั่ง `pwd` เพื่อแสดงตำแหน่งที่ต้องการคัดลอกข้อมูล
* จากนั้นพิมพ์คำสั่ง `tree` เพื่อตรวจสอบไฟล์ที่อยู่ในไดเรกทอรี `linux_ws` ผลลัพธ์ดังตัวอย่างต่อไปนี้
```
$ tree
.
├── encode-decode.py
└── IoTtweetRPi
    ├── IoTtweet.py
    ├── README.md
    ├── simple_read_cpu_temp.py
    └── WriteDashboard.py

1 directory, 5 files

```
* ในตัวอย่างนี้ จะคัดลอกไฟล์ชื่อ `encode-decode.py` ไปยังเครื่องลูกข่าย `client` โดยจะนำไปเก็บไว้ที่ตำแหน่ง ดังนี้
```
$ pwd
/home/mrolarik/Desktop/ws/linux_ws
```

* ดังนั้นสามารถใช้คำสั่งดังต่อไปนี้ในการคัดลอกไฟล์จากเครื่อง `server` มายังเครื่อง `client`
```
$ rsync -v --progress ros@192.168.1.55:/home/ros/Desktop/linux_ws/encode-decode.py .
ros@192.168.1.55's password: 
encode-decode.py
             23 100%   22.46kB/s    0:00:00 (xfr#1, to-chk=0/1)

sent 43 bytes  received 117 bytes  64.00 bytes/sec
total size is 23  speedup is 0.14
```

จากตัวอย่างข้างต้น อธิบายได้ดังต่อไปนี้
* `-v --progress` หมายถึง ให้แสดงรายการคัดลอกข้อมูลจากเครื่อง `server` มายังเครื่อง `client`
* `ros@192.168.1.55` หมายถึง หมายเลข ip address ของเครื่อง `server` โดยใช้สิทธิ์ของผู้ใช้ระบบชื่อ `ros`
* `/home/ros/Desktop/linux_ws/encode-decode.py` หมายถึง ต้องการคัดลอกไฟล์ `encode-decode.py` ที่อยู่ในตำแหน่ง ``/home/ros/Desktop/linux_ws/`
* `.` หมายถึง ตำแหน่งของไดเรกทอรีปัจจุบัน

ดังนั้น เมื่อกดปุ่ม `enter` ระบบจะให้ป้อนรหัสผ่านของผู้ใช้ชื่อ `ros` ที่อยู่ที่เครื่อง `server` หมายเลข `192.168.1.55` จากนั้นก็จะแสดงข้อความการคัดลอกข้อมูล ดังตัวอย่างข้างต้น

* การคัดลอกข้อมูลนอกจากจะใช้เครื่องหมาย `.` หรือ `full stop` แทนไดเรกทอรีปัจจุบัน ยังสามารถอ้างอิงไปยังตำแหน่งที่ต้องการจัดเก็บได้โดยตรง เช่น

```
$ rsync -v --progress ros@192.168.1.55:/home/ros/Desktop/linux_ws/encode-decode.py /home/mrolarik/Desktop/ws/linux_ws/
ros@192.168.1.55's password: 
encode-decode.py
             23 100%   22.46kB/s    0:00:00 (xfr#1, to-chk=0/1)

sent 49 bytes  received 94 bytes  57.20 bytes/sec
total size is 23  speedup is 0.16
```

จากตัวอย่าง ตำแหน่งที่จัดเก็บข้อมูลคือ `/home/mrolarik/Desktop/ws/linux_ws/`

* สุดท้ายแล้วตรวจสอบไฟล์ที่คัดลอกมาจากเครื่อง server ด้วยคำสั่งดังต่อไปนี้
```
$ pwd
/home/mrolarik/Desktop/ws/linux_ws

$ tree
.
├── encode-decode.py
├── IoTtweet
│   ├── IoTtweet.py
│   ├── README.md
│   ├── simple_read_cpu_temp.py
│   └── WriteDashboard.py
├── iottweet_cpu_temp.py
├── iottweet_lscpu.py
└── IoTtweet.py

1 directory, 8 files
```

* จากตัวอย่างแสดงให้เห็นว่าไฟล์ `encode-decode.py` ถูกจัดเก็บในไดเรกทอรี `/home/mrolarik/Desktop/ws/linux_ws/` เป็นที่เรียบร้อย

## ตัวอย่างการใช้คำสั่ง rsync เพื่อส่งข้อมูลภายในเครื่องเดียวกัน

* คำสั่ง `rsync` นอกจากสามารถคัดลอกข้อมูลเพื่อส่งไปยังเครื่องอื่น ๆ หรือรับข้อมูลที่ส่งมาจากเครื่องอื่น ทั้งนี้ ยังสามารถคัดลอกข้อมูลภายในเครื่องเดียวกันได้ด้วย
* ในกรณีนี้ ทดสอบด้วยการสร้างไดเรกทอรีชื่อ `bk` มาเพื่อใช้เก็บข้อมูลที่จะทำการคัดลอก โดยใช้คำสั่งดังต่อไปนี้
```
$ mkdir bk
```

* จากนั้นพิมพ์คำสั่ง `tree` เพื่อดูโครงสร้างของไฟล์และโดเรกทอรี
```
$ tree
.
├── bk
├── encode-decode.py
└── IoTtweetRPi
    ├── IoTtweet.py
    ├── README.md
    ├── simple_read_cpu_temp.py
    └── WriteDashboard.py

2 directories, 5 files
```

* ขั้นตอนถัดไปคือการคัดลอกข้อมูล ในกรณีนี้จะทดสอบด้วยการคัดลอกข้อมูลทั้งหมดที่อยู่ในไดเรกทอรี `IoTtweetRPi` ไปเก็บไว้ยังไดเรกทอรี `bk` สามารถทำได้ดังต่อไปนี้
```
$ rsync -vr IoTtweetRPi/ bk/IoTtweetRPi
sending incremental file list
created directory bk/IoTtweetRPi
./
IoTtweet.py
README.md
WriteDashboard.py
simple_read_cpu_temp.py

sent 2,713 bytes  received 132 bytes  5,690.00 bytes/sec
total size is 2,388  speedup is 0.84
```

* ข้อมูลทั้งหมดที่อยู่ในไดเรกทอรี `IoTtweetRPi` จะถูกคัดลอกไปไว้ยังไดเรกทอรี `bk` โดยเก็บไว้ภายใต้ไดเรกทอรีย่อย `IoTtweetRPi`
* จากนั้นตรวจสอบไดเรกทอรีและไฟล์ด้วยคำสั่ง `tree`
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

### รายละเอียดเพิ่มเติม
* https://www.tecmint.com/rsync-local-remote-file-synchronization-commands/