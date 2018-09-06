## คำสั่ง `find`

`find` คือคำสั่งที่ใช้สำหรับค้นหาข้อมูลในลินุกซ์ สามารถพิมพ์คำสั่ง `find` เพื่อค้นหาข้อมูลได้ดังตัวอย่างต่อไปนี้

```
$ find
.
./tmp1
./tmp1/index.htm
./tmp1/index.html
./html
./html/index.html
```

* เมื่อพิมพ์คำสั่ง `find` เบื้องต้นโปรแกรมจะค้นหาข้อมูลที่ต้องการจากไดเรกทอรีปัจจุบันก่อน (Current Directory) ดังนั้น เมื่อพิมพ์คำสั่ง `find` ผลลัพธ์ที่ได้จึงแสดงข้อมูลไฟล์และไดเรอทอรีทั้งหมดที่อยู่ในไดเรกทอรีปัจจุบัน ดังผลลัพธ์ข้างต้น
* สามารถพิมพ์คำสั่ง `tree` เพื่อตรวจสอบข้อมูลไฟล์และไดเรกทอรีที่มีอยู่ในไดเรกทอรีปัจจุบัน ผลลัพธ์แสดงดังต่อไปนี้
```
$ tree
.
├── html
│   └── index.html
└── tmp1
    ├── index.htm
    └── index.html

2 directories, 3 files
```

* คำสั่ง `find .` เป็นการค้นหาข้อมูลจากไดเรกทอรีปัจจุบัน ซึ่งเครื่องหมาย full stop (`.`) ใช้แทนไดเรกทอรีปัจจุบัน ซึ่งได้ผลลัพธ์เช่นเดียวกับคำสั่ง `find` ผลลัพธ์ที่ได้แสดงดังต่อไปนี้
```
$ find .
.
./tmp1
./tmp1/index.htm
./tmp1/index.html
./html
./html/index.html
```

* หากต้องการค้นหาข้อมูลจากทั้งฮาร์ดดิสสามารถทำได้โดยใช้เครื่องหมาย slash (`/')  แสดงดังต่อไปนี้
```
$ find /

/initrd.img
/media
/media/kaveepoj
/media/kaveepoj/Ubuntu 17.10 amd641
/media/kaveepoj/Ubuntu 17.10 amd641/.disk
/media/kaveepoj/Ubuntu 17.10 amd641/.disk/base_installable
/media/kaveepoj/Ubuntu 17.10 amd641/.disk/casper-uuid-generic
/media/kaveepoj/Ubuntu 17.10 amd641/.disk/cd_type
/media/kaveepoj/Ubuntu 17.10 amd641/.disk/info
/media/kaveepoj/Ubuntu 17.10 amd641/.disk/release_notes_url
/media/kaveepoj/Ubuntu 17.10 amd641/boot
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/efi.img
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/font.pf2
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/grub.cfg
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/loopback.cfg
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/acpi.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/adler32.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/ahci.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/all_video.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/aout.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/appleldr.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/archelp.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/ata.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/at_keyboard.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/backtrace.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/bfs.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/bitmap.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/bitmap_scale.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/blocklist.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/boot.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/bsd.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/bswap_test.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/btrfs.mod
/media/kaveepoj/Ubuntu 17.10 amd641/boot/grub/x86_64-efi/bufio.mod
...
```

* หากต้องการดูตัวเลือก (option) ของคำสั่ง `find` สามารถพิมพ์คำสั่ง `find --help` จากนั้นโปรแกรมจะแสดงตัวเลือกทั้งหมด แสดงดังต่อไปนี้
```
$ find --help
Usage: find [-H] [-L] [-P] [-Olevel] [-D debugopts] [path...] [expression]

default path is the current directory; default expression is -print
expression may consist of: operators, options, tests, and actions:
operators (decreasing precedence; -and is implicit where no others are given):
      ( EXPR )   ! EXPR   -not EXPR   EXPR1 -a EXPR2   EXPR1 -and EXPR2
      EXPR1 -o EXPR2   EXPR1 -or EXPR2   EXPR1 , EXPR2
positional options (always true): -daystart -follow -regextype

normal options (always true, specified before other expressions):
      -depth --help -maxdepth LEVELS -mindepth LEVELS -mount -noleaf
      --version -xdev -ignore_readdir_race -noignore_readdir_race
tests (N can be +N or -N or N): -amin N -anewer FILE -atime N -cmin N
      -cnewer FILE -ctime N -empty -false -fstype TYPE -gid N -group NAME
      -ilname PATTERN -iname PATTERN -inum N -iwholename PATTERN -iregex PATTERN
      -links N -lname PATTERN -mmin N -mtime N -name PATTERN -newer FILE
      -nouser -nogroup -path PATTERN -perm [-/]MODE -regex PATTERN
      -readable -writable -executable
      -wholename PATTERN -size N[bcwkMG] -true -type [bcdpflsD] -uid N
      -used N -user NAME -xtype [bcdpfls]      -context CONTEXT

actions: -delete -print0 -printf FORMAT -fprintf FILE FORMAT -print 
      -fprint0 FILE -fprint FILE -ls -fls FILE -prune -quit
      -exec COMMAND ; -exec COMMAND {} + -ok COMMAND ;
      -execdir COMMAND ; -execdir COMMAND {} + -okdir COMMAND ;

Valid arguments for -D:
exec, help, opt, rates, search, stat, time, tree
Use '-D help' for a description of the options, or see find(1)

Please see also the documentation at http://www.gnu.org/software/findutils/.
You can report (and track progress on fixing) bugs in the "find"
program via the GNU findutils bug-reporting page at
https://savannah.gnu.org/bugs/?group=findutils or, if
you have no web access, by sending email to <bug-findutils@gnu.org>.
```

* หากต้องการค้นหาไฟล์หรือไดเรอทอรีโดยค้นหาจากชื่อสามารถทำได้โดยใช้ตัวเลือก `-name` ผลลัพธ์ที่ได้แสดงดังต่อไปนี้
```
$ find -name index.html
./tmp1/index.html
./html/index.html
``
หรือ
```
$ find . -name index.html
./tmp1/index.html
./html/index.html
```
ทั้งสองคำสั่ง `find -name index.html` และ `find . -name index.html` มีผลลัพธ์ที่เหมือนกัน ดังนั้นหากต้องการจะค้นหาไฟล์จากไดเรกทอรีปัจจุบันสามารถละทิ้งเครื่องหมาย `.` ได้








## คำสั่ง `locate`