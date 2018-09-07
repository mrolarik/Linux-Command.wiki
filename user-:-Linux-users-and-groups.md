ในระบบปฏิบัติการ Linux คำสั่งที่เกี่ยวข้องกับ `user` และ `group` มีคำสั่งมากมายให้เลือกใช้ เช่น

## whoami 
* `whoami` เป็นคำสั่งใช้แสดงรายชื่อผู้ใช้ (user) ที่กำลังทำงานอยู่ ณ ขณะนั้น แสดงดังตัวอย่างต่อไปนี้
```
$ whoami 
kaveepoj
```
จากตัวอย่างข้างต้นเมื่อพิมพ์คำสั่ง `whoami` ระบบจะแสดงรายชื่อของ `user` ที่กำลังใช้ระบบอยู่ซึ่งก็คือ `kaveepoj`

* คำสั่ง `whoami` เป็นคำสั่งที่ให้ผลลัพธ์เช่นเดียวกับคำสั่ง `id -un` ซึ่งคำสั่ง `id` เป็นคำสั่งที่แสดงรายละเอียดของ user และ group ผลลัพธ์ของคำสั่ง `id -un` แสดงดังต่อไปนี้
```
$ id -un
kaveepoj
```

## who
* `who` เป็นคำสั่งเพื่อใช้ตรวจสอบ `user` ที่กำลังเข้าใช้ระบบ แสดงดังตัวอย่างดังต่อไปนี้
```
$ who
kaveepoj tty2         2018-08-11 11:48 (:1)
kaveepoj pts/1        2018-09-05 09:40 (10.33.1.98)
```
จากตัวอย่างแสดงให้เห็นว่ามี `user` จำนวน 1 คนที่เข้าใช้ระบบ คือ `kaveepoj` โดยระบบยังแสดงรายละเอียดของ `user` ในการเข้าสู่ระบบ เช่น วันเวลา และหมายเลขเครื่องที่ใช้ล็อกอิน (Login) เข้าสู่ระบบ

* นอกจากคำสั่ง `who` ยังสามารถใช้คำสั่ง `w` ผลลัพธ์ที่ได้แสดงดังตัวอย่างต่อไปนี้
```
$ w 
 11:03:03 up 26 days, 23:32,  4 users,  load average: 1.20, 1.14, 1.10
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
kaveepoj tty2     :1               11ส.ค.18 26days 18days 12.73s /opt/google/chrome/chrome --type=utility --field-trial-handle=6149525672906926062,4008406365373249258,131072 --lang=e
kaveepoj pts/1    10.33.1.98       พ.09    3:43   2.45s  2.45s -bash
```
คำสั่ง `w` จะให้ผลลัพธ์ที่ละเอียดกว่า `who`

* หากต้องการดูวิธีการใช้คำสั่งสามารถพิมพ์ `who --help` เพื่อดูตัวเลือกต่าง ๆ ดังนี้
```
$ who --help
Usage: who [OPTION]... [ FILE | ARG1 ARG2 ]
Print information about users who are currently logged in.

  -a, --all         same as -b -d --login -p -r -t -T -u
  -b, --boot        time of last system boot
  -d, --dead        print dead processes
  -H, --heading     print line of column headings
      --ips         print ips instead of hostnames. with --lookup,
                    canonicalizes based on stored IP, if available,
                    rather than stored hostname
  -l, --login       print system login processes
      --lookup      attempt to canonicalize hostnames via DNS
  -m                only hostname and user associated with stdin
  -p, --process     print active processes spawned by init
  -q, --count       all login names and number of users logged on
  -r, --runlevel    print current runlevel
  -s, --short       print only name, line, and time (default)
  -t, --time        print last system clock change
  -T, -w, --mesg    add user's message status as +, - or ?
  -u, --users       list users logged in
      --message     same as -T
      --writable    same as -T
      --help     display this help and exit
      --version  output version information and exit

If FILE is not specified, use /var/run/utmp.  /var/log/wtmp as FILE is common.
If ARG1 ARG2 given, -m presumed: 'am i' or 'mom likes' are usual.

GNU coreutils online help: <http://www.gnu.org/software/coreutils/>
Full documentation at: <http://www.gnu.org/software/coreutils/who>
or available locally via: info '(coreutils) who invocation'
```

### นับจำนวน user ที่เข้าใช้ระบบ
* หากใช้เฉพาะคำสั่ง `who` จะแสดงรายชื่อผู้ login เข้าใช้ระบบทั้งหมด แต่หากต้องการใช้ระบบช่วยนับจำนวน สามารถทำได้ดังนี้ 
```
$ who --count
kaveepoj kaveepoj
# users=2
```
นอกจากจะใช้ตัวเลือก `count` ก็ยังสามารถใช้ตัวเลือก `q` ซึ่งผลลัพธ์ที่ได้จะไม่แตกต่างกัน

### ตรวจสอบวันเวลาที่เปิด (boot) ระบบครั้งล่าสุด
* Linux สามารถตรวจสอบวันเวลาล่าสุดที่ทำการเปิดหรือ boot ระบบ โดยใช้คำสั่ง `who` และตามด้วยตัวเลือก `b` หรือ `boot` แสดงดังตัวอย่างต่อไปนี้
```
$ who -b
         system boot  2018-08-11 11:29
```
จากตัวอย่างข้างต้น ระบบได้เปิดเครื่องมาตั้งแต่วันที่ 11 เดือนสิงหาคม 2018

* หากต้องการให้แสดงชื่อของแต่ละคอลัมน์สามารถเพิ่มตัวเลือกในการแสดงผลโดยใช้ตัวเลือก `H` แสดงดังตัวอย่างต่อไปนี้
```
$ who -bH
NAME     LINE         TIME                    PID COMMENT
         system boot  2018-08-11 11:29
```

### แสดงรายชื่อของ user พร้อมกับชื่อของแต่ละคอลัมน์
* การแสดงชื่อของ user ที่ล็อกอินเข้าสู่ระบบ โดยกำหนดให้แสดงชื่อของแต่ละคอลัมน์ (หัวตาราง) สามารถใช้ตัวเลือก `u` และ `H` ร่วมกัน แสดงดังตัวอย่างต่อไปนี้
```
$ who -uH
NAME     LINE         TIME             IDLE          PID COMMENT
kaveepoj tty2         2018-08-11 11:48  old         5678 (:1)
kaveepoj pts/1        2018-09-05 09:40   .         27199 (10.33.1.98)
suwich   pts/2        2018-09-07 10:26 00:12       27545 (10.33.1.98)
```

## users
* ในระบบปฏิบัติการ Linux อนุญาตให้สามารถเพิ่มผู้ใช้งาน (`user`) เพื่อให้ล็อกอินเข้ามาใช้ระบบได้ ดังนั้นจึงได้มีคำสั่งสำหรับเพิ่ม `user` คือ `useradd` และ `adduser` โดยที่ `useradd` เป็นคำสั่งที่มาพร้อมกับระบบ Linux แต่คำสั่ง `adduser` เป็นภาษาเพิร์ล (perl script) ที่คอยสั่งให้ `useradd` ทำงานอยู่เบื้องหลัง
* แต่ทั้งนี้คำสั่ง `adduser` ถูกออกแบบมาให้สามารถใช้งานได้ง่ายกว่า (user friendly) 

### adduser - คำสั่งสำหรับการเพิ่มผู้ใช้งานในระบบ Linux

* การเพิ่มผู้ใช้งานสามารถทำได้ดังตัวอย่างต่อไปนี้
```
$ sudo adduser suwich
[sudo] password for kaveepoj: 
Adding user `suwich' ...
Adding new group `suwich' (1001) ...
Adding new user `suwich' (1001) with group `suwich' ...
Creating home directory `/home/suwich' ...
Copying files from `/etc/skel' ...
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
Changing the user information for suwich
Enter the new value, or press ENTER for the default
	Full Name []: 
	Room Number []: 
	Work Phone []: 
	Home Phone []: 
	Other []: 
Is the information correct? [Y/n] y
```

* จากตัวอย่างข้างต้น ได้เพิ่มผู้ใช้งานชื่อ `suwich` ลงไปในระบบ Linux โดยระบบจะทำการสร้างโฮมไดเรกทอรี (home directory) ให้โดยอัตโนมัติ และทำการสร้างกลุ่ม (group) ใหม่ชื่อ `suwich` ขึ้นมาโดยอัตโนมัติ 
```
Adding new group `suwich' (1001) ...
Adding new user `suwich' (1001) with group `suwich' ...
Creating home directory `/home/suwich' ...
```

* จากนั้นระบบจะให้กรอกรหัสผ่าน (password) จำนวน 2 ครั้ง ซึ่งจะต้องกรอกให้ตรงกัน
```
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
```

* สุดท้ายให้กรอกรายละเอียดของผู้ใช้ และกด `enter` สุดท้ายเพื่อยืนยันความถูกต้องของข้อมูลให้กด `y` และกด `enter` เพื่อเพิ่มข้อมูลลงไปในระบบ
```
Enter the new value, or press ENTER for the default
	Full Name []: 
	Room Number []: 
	Work Phone []: 
	Home Phone []: 
	Other []: 
Is the information correct? [Y/n] y
```
* เมื่อเพิ่มข้อมูลผู้ใช้ `suwich` ลงไปแล้ว ผู้ใช้งานสามารถล็อกอินเข้าสู่ระบบได้ทันที
* สามารถตรวจสอบ `user` ที่เพิ่งทำการเพิ่มเข้าไปในระบบ โดยพิมพ์คำสั่งดังนี้
```
$ w 
 14:18:53 up 27 days,  2:48,  4 users,  load average: 1.20, 1.14, 1.11
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
kaveepoj tty2     :1               11ส.ค.18 27days 18days 12.84s /opt/google/chrome/chrome --type=utility --field-trial-handle=6149525672906926062,4008406365373249258,131072 --lang=e
kaveepoj pts/1    10.33.1.98       พ.09    3:19m  2.45s  2.45s -bash
suwich   pts/2    10.33.1.98       10:26    1.00s  0.18s  0.00s w
```

### passwd - คำสั่งสำหรับการเปลี่ยนรหัสผ่าน

* จากตัวอย่างข้างต้น ผู้ดูแลระบบ (admin) เพิ่มผู้ใช้ชื่อ `suwich` ลงไปในระบบทั้งนี้อาจกำหนดรหัสผ่าน (password) เบื้องต้นไว้ก่อน จากนั้นเมื่อผู้ใช้ `suwich` ทำการล็อกอินเข้าสู่ระบบ และหากต้องการที่จะเปลี่ยนรหัสผ่าน ผู้ใช้สามารถเปลี่ยนได้ด้วยตัวเองด้วยคำสั่ง `passwd`
```
$ passwd
Changing password for suwich.
(current) UNIX password: 
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
```

* ผลลัพธ์ข้างต้นแสดงให้เห็นว่าผู้ใช้ `suwich` ได้เปลี่ยนรหัสผ่านด้วยคำสั่ง `password` จากนั้นระบบจะให้กรอกรหัสผ่านเดิมเพื่อยืนยัน หากรหัสถูกต้องจะให้กรอกรหัสผ่านใหม่จำนวน 2 ครั้ง และหากไม่พบข้อผิดพลาดจะแสดงข้อความ `password updated successfully` ขึ้นมาแสดง

* แต่ทั้งนี้หากรหัสผ่านใหม่ที่กรอกลงไปสั้นจนเกินไปจะมีข้อความเตือน ดังนั้น ให้เปลี่ยนรหัสผ่านที่ยาวขึ้น
```
$ passwd
Changing password for suwich.
(current) UNIX password: 
Enter new UNIX password: 
Retype new UNIX password: 
You must choose a longer password
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
```

* ในกรณีที่พิมพ์รหัสผ่านผิดตั้งแต่เริ่มต้นระบบจะแสดงข้อความเตือนดังนี้
```
$ passwd
Changing password for suwich.
(current) UNIX password: 
passwd: Authentication token manipulation error
passwd: password unchanged
```

### ตรวจสอบผู้ใช้งานในระบบ (existing user)

* การตรวจสอบผู้ใช้งานที่มีอยู่ในระบบ Linux สามารถทำได้โดยใช้คำสั่งดังต่อไปนี้
```
$ getent passwd kaveepoj
kaveepoj:x:1000:1000:kaveepoj,,,:/home/kaveepoj:/bin/bash

$ getent passwd suwich
suwich:x:1001:1001:,,,:/home/suwich:/bin/bash
```

* หากมีรายชื่อผู้ใช้งานอยู่ในระบบ ระบบจะแสดงรายละเอียดของผู้ใช้งานให้ทราบ จากตัวอย่างข้างต้นผู้ใช้ `kaveepoj` อยู่ในกลุ่ม (`group`) `1000` และผู้ใช้ `suwich` อยู่ในกลุ่ม `1001`
* หากไม่มีรายชื่อผู้ใช้งานอยู่ในระบบ ระบบก็จะไม่แสดงรายข้อมูลใด ๆ ออกมา

### ตรวจสอบกลุ่ม (group) ของผู้ใช้งานในระบบ

* การตรวจสอบกลุ่มของผู้ใช้งานระบบสามารถทำได้โดยใช้คำสั่งดังต่อไปนี้
```
$ getent group kaveepoj
kaveepoj:x:1000:

$ getent group suwich
suwich:x:1001:
```

* จากตัวอย่างข้างต้นแสดงให้เห็นว่าผู้ใช้ `kaveepoj` อยู่ในกลุ่ม `1000` และ `suwich`อยู่ในกลุ่ม `1001`

* นอกจากคำสั่ง `getent group` ยังสามารถใช้คำสั่ง `groups` เพื่อตรวจสอบกลุ่มของผู้ใช้ได้เช่นเดียวกัน แสดงดังตัวอย่างต่อไปนี้
```
$ groups kaveepoj
kaveepoj : kaveepoj adm cdrom sudo dip plugdev lpadmin sambashare docker

$ groups suwich
suwich : suwich
```
* จากตัวอย่างแสดงให้เห็นว่าผู้ใช้ `kaveepoj` อยู่ในกลุ่มหลายกลุ่ม ได้แก่ `kaveepoj, adm, cdrom, sudo, dip และ lpadmin` เป็นต้น สำหรับผู้ใช้ `suwich` อยู่ในกลุ่ม `suwich` เท่านั้น

### ตรวจสอบ `id` ของผู้ใช้งานในระบบ

* นอกจากจะตรวจสอบรายชื่อและกลุ่มของผู้ใช้ระบบด้วยคำสั่ง `getent` ยังสามารถใช้คำสั่ง `id` ในการตรวจสอบได้เช่นเดียวกัน การตรวจสอบแสดงดังตัวอย่างต่อไปนี้
```
$ id kaveepoj
uid=1000(kaveepoj) gid=1000(kaveepoj) groups=1000(kaveepoj),4(adm),24(cdrom),27(sudo),30(dip),46(plugdev),118(lpadmin),128(sambashare),999(docker)

$ id suwich
uid=1001(suwich) gid=1001(suwich) groups=1001(suwich)
```
* จากตัวอย่าง ผู้ใช้ `kaveepoj` มี `uid` หรือ `user id` คือ `1000` และอยู่ใน `gid` หรือ `group id` คือ `1000` 
* และผู้ใช้ `suwich` มี `uid` คือ `1001` และ `gid` คือ `1001`

ทั้งนี้ หากไม่มี `user` อยู่ในระบบจะแสดงผลลัพธ์ดังต่อไปนี้
```
$ id olarik
id: ‘olarik’: no such user
```

### เพิ่มผู้ใช้งานเข้าไปในกลุ่ม (group)

* ระบบ Linux อนุญาตให้ผู้ใช้งานสามารถอยู่ได้หลายกลุ่ม ตัวอย่างต่อไปนี้
```
$ sudo adduser suwich docker
[sudo] password for kaveepoj: 
Adding user `suwich' to group `docker' ...
Adding user suwich to group docker
Done.
```
* จากตัวอย่างข้างต้น ได้เพิ่มผู้ใช้ `suwich` ให้เข้าอยู่ในกลุ่ม `docker` 
* จากนั้นใช้คำสั่ง `groups` สำหรับตรวจสอบ ดังตัวอย่างต่อไปนี้ 
```
$ groups suwich
suwich : suwich docker
```
* ผลลัพธ์แสดงให้เห็นว่าผู้ใช้ `suwich` อยู่ในกลุ่ม 2 กลุ่มคือ `suwich และ docker` 

### ลบผู้ใช้งานออกจากกลุ่ม 
* การลบผู้ใช้งานออกจากกลุ่ม (group) สามารถทำได้โดยใช้คำสั่ง `delsuer` 

```
$ deluser suwich docker
/usr/sbin/deluser: Only root may remove a user or group from the system.
```
* จากตัวอย่างข้างต้น เกิดข้อผิดพลาดในการลบผู้ใช้งานออกจากกลุ่มเนื่องจากระบบต้องการใช้สิทธิ์ของ `root` เท่านั้นในการลบ ดังนั้นต้องใช้คำสั่ง `sudo` เพื่อใช้สิทธิ์ของ `root` ในการลบ แสดงดังตัวอย่างต่อไปนี้
```
$ sudo deluser suwich docker
Removing user `suwich' from group `docker' ...
Done.
```
* เมื่อลบผู้ใช้งาน `suwich` ออกจากกลุ่ม `docker` จากนั้นสามารถตรวจสอบความถูกต้อง ดังตัวอย่างต่อไปนี้
```
$ groups suwich
suwich : suwich
```
### ลบผู้ใช้งาน (remove user)

* หากต้องการลบผู้ใช้ (user) ออกจาก Linux สามารถทำได้โดยใช้คำสั่ง `userdel` โดยมีตัวเลือกให้เลือกใช้ดังต่อไปนี้
```
$ userdel --help
Usage: userdel [options] LOGIN

Options:
  -f, --force                   force removal of files,
                                even if not owned by user
  -h, --help                    display this help message and exit
  -r, --remove                  remove home directory and mail spool
  -R, --root CHROOT_DIR         directory to chroot into
  -Z, --selinux-user            remove any SELinux user mapping for the user
```
* ในกรณีนี้ จะทำการสร้างผู้ใช้ชื่อ `alex` เพื่อนำมาใช้สำหรับการทดสอบการลบผู้ใช้ ดังนั้น การเพิ่มข้อมูลผู้ใช้ `alex` สามารถทำได้ตามคำสั่งต่อไปนี้
```
$ sudo adduser alex
[sudo] password for kaveepoj: 
Adding user `alex' ...
Adding new group `alex' (1003) ...
Adding new user `alex' (1002) with group `alex' ...
Creating home directory `/home/alex' ...
Copying files from `/etc/skel' ...
Enter new UNIX password: 
Retype new UNIX password: 
passwd: password updated successfully
Changing the user information for alex
Enter the new value, or press ENTER for the default
	Full Name []: 
	Room Number []: 
	Work Phone []: 
	Home Phone []: 
	Other []: 
Is the information correct? [Y/n] y
```
* เมื่อเพิ่มผู้ใช้ `alex` เสร็จเรียบร้อยสามารถตรวจสอบข้อมูลของผู้ใช้โดยพิมพ์คำสั่ง ดังต่อไปนี้
```
$ cat /etc/passwd | gred alex
alex:x:1003:1003:,,,:/home/alex:/bin/bash
```
จากผลลัพธ์แสดงให้เห็นว่าผู้ใช้ `alex` ที่เพิ่มเข้าไปอยู่ในกลุ่ม `gid` ที่ `1003`

* จากนั้นสามารถลบผู้ใช้ชื่อ `alex` ดังคำสั่งต่อไปนี้
```
$ sudo userdel -r alex
userdel: alex mail spool (/var/mail/alex) not found
```
* โดยที่ตัวเลือก `r` หรือ `remove` เป็นตัวเลือกที่จะลบโฮมไดเรกทอรีของ `alex` ออกไปด้วย ดังนั้นหากไม่กำหนด `r` ระบบก็จะไม่ลบโฮมไดเรกทอรี `alex` ออกจากระบบ
* จากตัวอย่างสามารถตรวจสอบว่าโฮมไดเรกทอรีของ `alex` ถูกลบไปหรือไม่โดยพิมพ์คำสั่ง
```
$ cd /home/
$ ls 
kaveepoj  lost+found  suwich
```
* จากตัวอย่าง `cd /home/` หมายถึงการไปยังโฮมไดเรกทอรี จากนั้นใช้คำสั่ง `ls` เพื่อดูโฮมไดเรกทอรี จากตัวอย่งาแสดงให้เห็นว่ามีจำนวน 2 ไดเรกทอรีคือ `kaveepoj` ซึ่งเป็นของผู้ใช้ `kaveepoj` และของผู้ใช้ `suwich`

## กลุ่ม (group)

### สร้างกลุ่ม (add group)

* การสร้างกลุ่มทำได้โดยใช้คำสั่ง `groupadd` แสดงดังตัวอย่างต่อไปนี้
```
$ sudo groupadd jit
```
* จากคำสั่งข้างต้น คำสั่ง `sudo` เพื่อใช้สิทธิ์ของ `root` สำหรับสร้างกลุ่มชื่อ `jit`
* หากกลุ่มที่สร้างขึ้นมาใหม่ซ้ำกับกลุ่มเดิมที่มีอยู่ในระบบ จะแสดงข้อความเตือนดังต่อไปนี้
```
$ sudo groupadd jit
groupadd: group 'jit' already exists
```

* เมื่อเพิ่มกลุ่มด้วยคำสั่ง `groupadd` เป็นที่เรียบร้อย จากนั้นสามารถตรวจสอบกลุ่มที่สร้างขึ้น โดยข้อมูลของกลุ่มจะอยู่จัดเก็บอยู่ที่ไฟล์ `group` ที่อยู่ในไดเรกทอรี `/etc` โดยใช้คำสั่งดังต่อไปนี้
```
$ grep jit /etc/group
jit:x:1002:
```

* ผลลัพธ์แสดงให้เห็นว่ากลุ่ม `jit` มี `gid` คือ `1002`
* นอกจากนั้นยังสามารถตรวจสอบกลุ่มด้วยคำสั่งที่แตกต่างกัน ดังต่อไปนี้
```
$ cat /etc/group | grep jit
jit:x:1002:
```

* จากตัวอย่างสังเกตได้ว่ามีคำสั่ง Linux ทั้งสิ้น 2 คำสั่งประกอบด้วย `cat /etc/group` และ `grep jit` ทั้งนี้การเชื่อม 2 คำสั่งเข้าด้วยกันใช้เครื่องหมาย `|` ซึ่งเรียกว่า `pipe` 
* จากตัวอย่าง `cat /etc/group | grep jit` ผลลัพธ์ (output) ที่ได้จากคำสั่งแรกคือ `cat /etc/group` จะถูกส่งต่อไปเป็นอินพุท (input) ของคำสั่งที่สอง `grep jit`
* โดยที่คำสั่ง `cat` ในที่นี้หมายถึง การเรียกดูข้อมูลที่อยู่ในไฟล์ `/etc/group` และคำสั่ง `grep` คือการค้นหาข้อความ `jit`
* ผลลัพธ์ที่ได้คือ `jit:x:1002` นั่นแสดงว่ามีกลุ่ม `jit` ที่สร้างขึ้นมาใหม่และมี `gid` คือ `1002`

### ลบกลุ่ม (delete group)

* การลบกลุ่มออกจากระบบสามารถทำได้โดยใช้คำสั่ง `groupdel` แสดงดังตัวอย่างต่อไปนี้
```
$ sudo groupdel jit
```
* จากคำสั่งข้างต้นกลุ่ม `jit` จะถูกลบออกจากระบบสามารถใช้คำสั่ง `cat /etc/group | grep jit` เพื่อตรวจสอบ ในกรณีนี้จะไม่ปรากฎข้อความใด ๆ บนหน้าจอ `Terminal` เนื่องจากไม่มีกลุ่ม `jit` ในระบบ

### การแก้ไขชื่อกลุ่ม (rename group)

* หากต้องการที่จะเปลี่ยนแปลงชื่อกลุ่มสามารถใช้คำสั่ง `groupmod` ตัวอย่างการเปลี่ยนชื่อกลุ่มแสดงดังตัวอย่างต่อไปนี้
```
$ sudo groupadd jit
```
จากตัวอย่างก่อนหน้าได้ลบกลุ่ม `jit` ออกจากระบบ จึงทำให้ต้องเพิ่มกลุ่ม `jit` เข้าไปในระบบอีกครั้งด้วยคำสั่ง `groupadd`
* จากนั้นสามารถแก้ไขชื่อกลุ่มโดยใช้คำสั่ง `groupmod` โดยใช้ตัวเลือกคือ `n` หรือ `new-name` คำสั่งการแก้ไขชื่อกลุ่มแสดงดังตัวอย่างต่อไปนี้
```
$ sudo groupmod -n jit_new jit
```
* จากตัวอย่างข้างต้น `jit_new` คือชื่อกลุ่มใหม่ และ `jit` คือชื่อกลุ่มเดิม จากนั้นสามารถตรวจสอบการเปลี่ยนแปลงชื่อกลุ่ม ด้วยคำสั่งต่อไปนี้
```
$ cat /etc/group | grep jit
jit_new:x:1002:
```
* จากตัวอย่างได้ทดสอบด้วยการค้นหา `jit` แต่สิ่งที่ระบบแสดงผลลัพธ์ออกมาคือ `jit_new` นั่นแสดงว่ากลุ่ม `jit` ถูกเปลี่ยนเป็น `jit_new` เป็นที่เรียบร้อย


## รายละเอียดเพิ่มเติม
* https://askubuntu.com/questions/345974/what-is-the-difference-between-adduser-and-useradd