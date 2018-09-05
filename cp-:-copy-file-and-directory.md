`cp` เป็นคำสั่งในการคัดลอก (copy) ไดเร็กทรอรี่และไฟล์ โดยสามารถคัดลอกได้มากกว่า 1 ไฟล์หรือไดเร็กทรอรี่

## การเรียกใช้คำสั่ง `cp`

* หากพิมพ์คำสั่ง `cp` ลงไปยัง Terminal จะเกิดข้อผิดพลาด และแสดงคำสั่ง `cp --help` เพื่อให้ตรวจสอบคำสั่งและวิธีการใช้คำสั่ง `cp` ดังนี้
```
$ cp
cp: missing file operand
Try 'cp --help' for more information.
```

* ดังนั้น หากต้องการดูคู่มือการใช้งานคำสั่ง `cp` สามารถทำได้ได้พิมพ์คำสั่ง ดังต่อไปนี้
```
$ cp --help
Usage: cp [OPTION]... [-T] SOURCE DEST
  or:  cp [OPTION]... SOURCE... DIRECTORY
  or:  cp [OPTION]... -t DIRECTORY SOURCE...
Copy SOURCE to DEST, or multiple SOURCE(s) to DIRECTORY.

Mandatory arguments to long options are mandatory for short options too.
  -a, --archive                same as -dR --preserve=all
      --attributes-only        don't copy the file data, just the attributes
      --backup[=CONTROL]       make a backup of each existing destination file
  -b                           like --backup but does not accept an argument
      --copy-contents          copy contents of special files when recursive
  -d                           same as --no-dereference --preserve=links
  -f, --force                  if an existing destination file cannot be
                                 opened, remove it and try again (this option
                                 is ignored when the -n option is also used)
  -i, --interactive            prompt before overwrite (overrides a previous -n
                                  option)
  -H                           follow command-line symbolic links in SOURCE
  -l, --link                   hard link files instead of copying
  -L, --dereference            always follow symbolic links in SOURCE
  -n, --no-clobber             do not overwrite an existing file (overrides
                                 a previous -i option)
  -P, --no-dereference         never follow symbolic links in SOURCE
  -p                           same as --preserve=mode,ownership,timestamps
      --preserve[=ATTR_LIST]   preserve the specified attributes (default:
                                 mode,ownership,timestamps), if possible
                                 additional attributes: context, links, xattr,
                                 all
      --no-preserve=ATTR_LIST  don't preserve the specified attributes
      --parents                use full source file name under DIRECTORY
  -R, -r, --recursive          copy directories recursively
      --reflink[=WHEN]         control clone/CoW copies. See below
      --remove-destination     remove each existing destination file before
                                 attempting to open it (contrast with --force)
      --sparse=WHEN            control creation of sparse files. See below
      --strip-trailing-slashes  remove any trailing slashes from each SOURCE
                                 argument
  -s, --symbolic-link          make symbolic links instead of copying
  -S, --suffix=SUFFIX          override the usual backup suffix
  -t, --target-directory=DIRECTORY  copy all SOURCE arguments into DIRECTORY
  -T, --no-target-directory    treat DEST as a normal file
  -u, --update                 copy only when the SOURCE file is newer
                                 than the destination file or when the
                                 destination file is missing
  -v, --verbose                explain what is being done
  -x, --one-file-system        stay on this file system
  -Z                           set SELinux security context of destination
                                 file to default type
      --context[=CTX]          like -Z, or if CTX is specified then set the
                                 SELinux or SMACK security context to CTX
      --help     display this help and exit
      --version  output version information and exit
```

* จากตัวอย่างข้างต้น โดยหลักแล้วคำสั่ง `cp` คือการคัดลอกจากต้นทาง (SOURCE) ไปยังปลายทาง (DESTINATION: DEST)
```
$ cp --help
Usage: cp [OPTION]... [-T] SOURCE DEST
  or:  cp [OPTION]... SOURCE... DIRECTORY
  or:  cp [OPTION]... -t DIRECTORY SOURCE...
Copy SOURCE to DEST, or multiple SOURCE(s) to DIRECTORY.
```
## การคัดลอกไฟล์จำนวน 1 ไฟล์ 

* เริ่มต้นด้วยการพิมพ์คำสั่ง `tree` เพื่อดูโครงสร้างของไดเร็กทรอรี่และไฟล์ ดังนี้
```
$ tree
.
├── index.html
├── test.html
├── test.py
├── test.txt
├── tmp
└── weather.py

1 directory, 5 files
```
จากตัวอย่าง ไดเร็กทรอรี่ป้จจุบัน ประกอบไปด้วย `1 directory, 5 files` 

* หากต้องการคัดลอก (copy) ไฟล์ที่ชื่อ `index.html` ไปไว้ในไดเร็กทรอรี่ที่ชื่อ `tmp` สามารถทำได้โดย
```
$ cp index.html tmp/
```
สามารถใช้คำสั่ง `tree` เพื่อดูผลการคัดลอกไฟล์ ผลลัพธ์แสดงดังต่อไปนี้
```
$ tree
.
├── index.html
├── test.html
├── test.py
├── test.txt
├── tmp
│   └── index.html
└── weather.py

1 directory, 6 files
```
สังเกตุได้ว่าไฟล์ `index.html` ถูกคัดลอกไปไว้ในไดเร็กทรอรี่ `tmp` เป็นที่เรียบร้อย จำนวนไฟล์จึงเพิ่มจาก 5 ไฟล์เป็น `6 ไฟล์`


## การคัดลอกไฟล์จำนวนมากกว่า 1 ไฟล์ 

* คำสั่ง `cp` อนุญาตให้สามารถคัดลอกไฟล์หรือไดเร็กทรอรี่ได้มากกว่า 1 ตัวอย่างคำสั่งการคัดลอกไฟล์มากกว่า 1 ไฟล์ แสดงดังต่อไปนี้

```
$ cp test.html weather.py tmp/
```
จากตัวอย่างทำการคัดลอกไฟล์ `test.html และ weather.py` ซึ่งก็คือ SOURCE ไปไว้ยังไดเร็กทรอรี่ `tmp/` ซึ่งก็คือ `DEST` ดังนั้น ในกรณีที่คัดลอกไฟล์มากกว่า 1 ไฟล์ อาร์กิวเม้น (Argument) ที่ส่งไปให้คำสั่ง `cp` โดยตัวแรกไปจนถึงตัวที่ n-1 จะเป็น `SOURCE` และตัวสุดท้าย (ตัวที่ n) จะเป็น `DEST` โดยอัตโนมัติ

จากนั้นพิมพ์คำสั่ง `tree` เพื่อดูความเปลี่ยนแปลงของไฟล์และไดเร็กทรอรี่
```
$ tree
.
├── index.html
├── test.html
├── test.py
├── test.txt
├── tmp
│   ├── index.html
│   ├── test.html
│   └── weather.py
└── weather.py

1 directory, 8 files
```

## การคัดลอกไฟล์โดยใช้สัญลักษณ์พิเศษ (Special Symbol)

### การคัดลอกไฟล์โดยใช้สัญญลักษณ์ `asterisk` หรือ `*`

* ในกรณีนี้จะใช้สัญลักษณ์ที่เรียกว่า `asterisk` หรือเครื่องหมายดอกจันทน์ `*` เพื่อช่วยในการคัดลอกข้อมูล 
* เริ่มต้นด้วยการสร้างไดเร็กทรอรี่ใหม่ที่ชื่อ `html` โดยใช้คำสั่ง `mkdir` ดังนั้นคำสั่งที่ใช้ในการสร้างไดเร็กทรอรี่ แสดงดังต่อไปนี้
```
$ mkdir html
```

ใช้คำสั่ง `tree` เพื่อดูรายละเอียดโครงสร้างของไดเร็กทรอรี่ปัจจุบัน
```
$ tree
.
├── html
├── index.html
├── test.html
├── test.py
├── test.txt
├── tmp
│   ├── index.html
│   ├── test.html
│   └── weather.py
└── weather.py

2 directories, 8 files
```
* ขั้นตอนต่อไป ทดสอบการคัดลอกไฟล์โดยใช้เครื่องหมาย `asterisk` โดยการคัดลอกไฟล์ที่มีนามสกุล `.html` ไปไว้ในไดเร็กทรอรี่ `html` สามารถทำได้ดังนี้
```
$ cp *.html html/
```
จากนั้นใช้คำสั่ง `tree` เพื่อดูผลลัพธ์จากการคัดลอก
```
$ tree
.
├── html
│   ├── index.html
│   └── test.html
├── index.html
├── test.html
├── test.py
├── test.txt
├── tmp
│   ├── index.html
│   ├── test.html
│   └── weather.py
└── weather.py
```
จากผลลัพธ์แสดงให้เห็นว่าไฟล์ที่มีนามสกุล `.html` ซึ่งมีทั้งหมด 2 ไฟล์ (index.html และ test.html) ถูกคัดลอกไปไว้ในไดเร็กทรอรี่ `html` นั่นแสดงให้เห็นว่าเครื่องหมาย `asterisk` หรือ `*` คือเครื่องหมายที่ใช้แทนตัวอักษรกี่ตัวก็ได้ ดังนั้น `*.html` จึงหมายถึง ทุกไฟล์ที่มีนามสกุล `.html`

### การคัดลอกไฟล์โดยใช้สัญญลักษณ์ `question mask` หรือ `?`
* เริ่มต้นด้วยการสร้างไดเร็กทรอรี่ใหม่ที่ชื่อ `backup` โดยใช้คำสั่ง `mkdir` ดังนั้นคำสั่งที่ใช้ในการสร้างไดเร็กทรอรี่ แสดงดังต่อไปนี้
```
$ mkdir backup
```
* ขั้นตอนต่อไปคือสร้างไฟล์เพื่อใช้ในการทดสอบโดยใช้คำสั่ง `touch` โดยคำสั่ง `touch` คือคำสั่งสำหรับการสร้างไฟล์เปล่า การสร้างไฟล์ทำได้ดังต่อไปนี้
```
touch index.htm
```

จากนั้นใช้คำสั่ง `tree` เพื่อดูโครงสร้าง
```
$ tree
.
├── backup
├── html
│   ├── index.html
│   └── test.html
├── index.htm
├── index.html
├── test.html
├── test.py
├── test.txt
├── tmp
│   ├── index.html
│   ├── test.html
│   └── weather.py
└── weather.py

3 directories, 11 files
```

* การคัดลอกไฟล์โดยใช้เครื่องหมาย `question mask` หรือ `?` สามารถทำได้ดังนี้
```
$ cp *.h?? backup/
```
* จากคำสั่งข้างต้น `*.h??` หมายถึง ไฟล์ทุกไฟล์ (โดยดูจากเครื่องหมาย `*`) ที่มีนามสกุลที่ขึ้นต้นด้วยตัวอักษร `h` ตามด้วยตัวอักษรใด ๆ จำนวน 2 ตัวอักษร (เครื่องหมาย `?` จำนวน 2 เครื่องหมาย) ในไดเร็กทรอรี่ปัจจุบันมีไฟล์ที่มีนามสกุลขึ้นต้นด้วยตัว `h` คือ `index.html` และ `index.htm` แต่เมื่อใช้คำสั่ง `*.h??` จึงหมายถึงไฟล์ที่ชื่อ `index.htm` จำนวนไฟล์เดียวเท่านั้น ดังนั้น คำสั่ง `cp index.h?? backup/` จึงเป็นการคัดลอกไฟล์ `index.htm` ไปไว้ที่ไดเร็กทรอรี่ `backup`

จากนั้นใช้คำสั่ง `tree` เพื่อดูผลลัพธ์จากการคัดลอก
```
$ tree
.
├── backup
│   └── index.htm
├── html
│   ├── index.html
│   └── test.html
├── index.htm
├── index.html
├── test.html
├── test.py
├── test.txt
├── tmp
│   ├── index.html
│   ├── test.html
│   └── weather.py
└── weather.py

3 directories, 12 files
```