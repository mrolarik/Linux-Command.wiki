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

## ตัวอย่างการใช้คำสั่ง `rsync`

* ตัวอย่างต่อไปนี้จะทดสอบการส่งข้อมูลจากเครื่องลูกข่าย (client) ไปยังเครื่องแม่ข่าย (server) โดยใช้คำสั่ง `rsync`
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











### รายละเอียดเพิ่มเติม
* https://www.tecmint.com/rsync-local-remote-file-synchronization-commands/