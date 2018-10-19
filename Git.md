# Git
Git คือ Version Control แบบ Distributed ตัวหนึ่ง เป็นระบบที่ใช้จัดเก็บและควบคุมการเปลี่ยนแปลงที่เกิดขึ้นกับไฟล์ชนิดใดก็ได้ ไม่ว่าจะเป็น Text File หรือ Binary File (จากนี้จะขอเรียก Text File หรือ Binary File รวมกันว่า Source Code)

## Track version ของ Source Code ย้อนกลับได้

เมื่อจัดเก็บไฟล์เข้าไปในระบบของ Git จะเรียกว่า Git Repository ซึ่งเก็บสำรองข้อมูลและการเปลี่ยนแปลงของ Source Code ทำให้สามารถย้อนกลับไปที่เวอร์ชั่นใดๆ ก่อนหน้า และดูรายละเอียดการเปลี่ยนแปลงของแต่ละเวอร์ชั่นได้ นอกจากนั้นยังสามารถดูได้ว่าใครเป็นคนแก้ไข

## ช่วยในการพัฒนาซอฟต์แวร์เป็นทีม

Git สามารถเก็บบันทึกการเปลี่ยนแปลงของ Source Code เวอร์ชั่นล่าสุดไว้ที่ Local Repository ซึ่งสามารถทำงานได้โดยที่ไม่ต้องต่อกับอินเตอร์เน็ต และเมื่อต้อง Update การเปลี่ยนแปลงของ Source Code เวอร์ชั่นล่าสุดให้กับเพื่อนร่วมทีมก็สามารถที่จะ Push ขึ้นไปเก็บที่ Remote Repository (Git Hosting) และเพื่อนร่วมทีมก็สามารถ Pull เวอร์ชั้นล่าสุดนั้นมารวม (Auto Merge) ที่เครื่องของเขาเอง ทำให้ Source Code ที่พัฒนาร่วมกันกับคนภายในทีมเป็นเวอร์ชั่นล่าสุดเสมอ

## Git Status

สถานะของ Source Code ที่เก็บอยู่ในระบบของ Git นั้นมีดั่งนี้

* 	Untracked เป็นสถานะที่ Source Code ถูกเพิ่มเข้ามาใหม่และยังไม่ได้ถูกเก็บไว้ในระบบของ Git
* 	Working Directory เป็นสถานะที่กำลังมีการเปลี่ยนแปลงหรือแก้ไข Source Code หรืออาจจะเรียกสถานะนี้ว่า Modified
* 	Staged เป็นสถานะที่ Source Code กำลังเตรียมที่จะ Commit เพื่อยืนยันการเปลี่ยนแปลงก่อนที่จะเก็บลงในสถานะ Local Repository
* 	Local Repository เป็นสถานะที่มีการเก็บบันทึกข้อมูลการเปลี่ยนแปลงของ Source Code ลงไปที่ Git Repository ที่เป็น Local (ที่เครื่องตัวเอง)
* 	Remote Repository เป็นสถานะที่มีการเก็บบันทึกข้อมูลการเปลี่ยนแปลงของ Source Code ลงไปที่ Git Repository ที่เป็น Hosting (ที่เครื่องเซิร์ฟเวอร์)

Git สามารถที่จะติดตั้งได้ทั้ง Windows, Mac OS X, Linux ซึ่ง Download ได้จาก https://git-scm.com สำหรับการติดตั้งแนะนำว่าควรใช้เวอร์ชั่นล่าสุด เหตุผลเพราะมีการแก้บั๊กและเพิ่มคำอธิบายให้เข้าใจยิ่งขึ้นในเวอร์ชั่นใหม่

เมื่อติดตั้งเสร็จแล้วสามารถตรวจสอบ Git Version ได้จากคำสั่งนี้ (Max OS X, Linux ใช้ Terminal ส่วนใน Windows ใช้ ฺGit Bash ติดตั้งมาพร้อมกับ Git)

`> $git --version`

## Git Command Line
![](https://cdn-images-1.medium.com/max/1600/1*Gc_F0SvvPRvF2MoaYAdNAw.jpeg)

Command Line ทำให้เข้าใจพื้นฐานของ Git ได้ดีกว่าการใช้ Git-GUI Client และมีส่วนที่มีแค่ Command Line เท่านั้นที่ทำได้ เมื่อเข้าใจพื้นฐานแล้วสามารถที่จะใช้ Git-GUI Client ตัวไหนก็ได้ หรือใช้แค่ Command Line อย่างเดียว

## Git Config
เป็นคำสั่งที่ใช้แสดงและกำหนดข้อมูลของผู้ใช้เพื่อระบุตัวตน และคุณสมบัติอื่นๆ ของ Git

`> $git config --global --list #แสดงคุณสมบัติของ Git ทั้งหมด`

`> $git config --list          #แสดงคุณสมบัติของ Git เฉพาะ Repository นั้น`

การกำหนดชื่อและอีเมล์ของผู้ใช้

`> $git config --global user.name "Your Name"           #กำหนดชื่อผู้ใช้`

`> $git config --global user.email "example@email.com"  #กำหนดอีเมล์ของผู้ใช้`

`> $git config --global --list #ตรวจสองอีกครั้งหลังจากกำหนดค่าเสร็จแล้ว`

## Git Init
เป็นคำสั่งที่ใช้สร้างระบบของ Git ขึ้นมาภายใต้โฟลเดอร์หรือ Path นั้น โดยจะสร้างโฟลเดอร์ .git ขึ้นมาเพื่อใช้เก็บ สำรองข้อมูล การเปลี่ยนแปลงและคุณสมบัติอื่นๆ ของ Git
 `> $git init`

## Git Status
เป็นคำสั่งที่ใช้ตรวจสองสถานะของ Source Code ในระบบของ Git ซึ่งจะแสดงสถานะดั่งที่ได้อธิบายข้างต้นไปแล้ว
`> $git status`

## Git Add
เป็นคำสั่งที่ใช้เพิ่มการเปลี่ยนแปลงของ Source Code เข้าไปที่สถานะ Staged
`> $git add <file_name>`

`> $git add README.md    #เพิ่มไฟล์ชื่อ README.md เข้าไปที่สถานะ Staged`

`> $git add .            #ใช้ในกรณีที่มีหลายๆ ไฟล์และต้องการเพิ่มเข้าไปทั้งหมด`

## Git Commit
เป็นคำสั่งที่ใช้ยืนยัน Source Code ที่อยู่ในสถานะ Staged เข้าไปเก็บไว้ที่ Local Repository
`> $git commit -m "message"          #ยืนยันการเปลี่ยนแปลงพร้อมข้อความ`

`> $git commit -am "message"         #เพิ่มการเปลี่ยนแปลงและยืนยันพร้อมข้อความ`

`> $git commit                       #เพิ่มข้อความในโปรแกรม vi `

`> $git commit --amend -m "message"  #ยืนยันการเปลี่ยนแปลงพร้อมข้อความและ merge ลงใน commit ล่าสุด`

ถ้าต้องการเขียน Commit Message ยาวๆ สามารถใช้คำสั่ง Git commit ระบบจะเปิดโปรแกรม vi ให้เขียน Message 
## Git Log
เป็นคำสั่งที่ใช้แสดงประวัติของ Commit ที่เก็บไว้ใน Repository
`> $git log`

`> $git log --oneline`

`> $git log --oneline --decorate`

`> $git log --oneline --decorate --graph`

`> $git log --stat                #Diff from log`

`> $git log --grep="Message"      #Log by message`

`> $git log --after="2017-2-14"   #Log in date`

`> $git log --before="2017-2-14"  #Log in date`

`> $git log --author=pakin        #Log by user`

## Git Branch
เป็นคำสั่งที่ใช้ในแสดงและแตงกิ่งสาขาในการพัฒนา ซึ่งทำให้การพัฒนาซอฟต์แวร์มีความยืดยุ่นมากขึ้น
`> $git branch `

`> $git branch --all`

`> $git branch develop  #สร้าง branch ชื่อ develop`

`> $git branch --delete develop #ลบ branch ชื่อ develop`

`> $git push origin develop  #ส่งการเปลี่ยนแปลงลบ branch develop ไปยัง Remote ที่ชื่อ origin`

`> $git push --delete origin develop`

เรื่องของ Branch และ Tag นั้นมีความเกี่ยวข้องกับเรื่องของ Release Process ของการพัฒนาซอฟต์แวร์ ขึ้นอยู่กับการตกลงกันภายในทีมและรูปแบบที่เหมาะสมกับซอฟต์แวร์ที่กำลังพัฒนา ซึ่งเรียกเทคนิคนี้ว่า Branch Strategy(Git Workflow, Branching Models, Branching Workflow, Git Flow)

![](https://cdn-images-1.medium.com/max/1600/1*Kl1cHV9Co9D9cSrn5LI4JA.png)
## Git Checkout
เป็นคำสั่งที่ใช้ในการสลับ Working Directory ไปยัง Branch หรือ Commit ที่เราระบุ คำสั่งนี้ยังสามารถให้งานได้ในอีกหลายๆ แบบ
                                                                                                                              `> $git checkout <branch name, commit id> #ย้ายการทำงานไปที่ Branch หรือ commit_id ที่ระบุ   `

`> $git checkout -b test  #สร้าง branch ชื่อ test และทำการสลับการทำงานมาที่ Branch นี้`

`> $git checkout -- <file name> #ยกเลิกการเปลี่ยนแปลงของไฟล์ใน Working Directory`

`> $git checkout <branch name> <file name>  #เลือกแค่บางไฟล์จาก Branch อื่น เข้ามา Merge กับ Working Directory ที่กำลังทำงาน`

`> $git checkout --patch <branch name> <file name> #คำสั่งนี้จะเหมือนคำสั่งด้านบนแต่จะมีโหมดตอบโต้กับผู้ใช้ในการเลือกสถานะของไฟล์ที่ระบุ`

## Git Reset
เป็นคำสั่งที่ใช้ย้อนกลับไปที่เวอร์ชั่นไดๆ ก่อนหน้า โดยระบุ ฺBranch หรือ Commit Id (SH-1 แบบย่อของ Commit 7 ตัว เช่น 4bcb295) ซึ่งมี Option ที่สำคัญ 3 ตัวดั่งนี้
* 	soft ย้อนการเปลี่ยนแปลง และคงสถานะการเปลี่ยนแปลงของ Source Code ไว้ที่สถานะ Staged
* 	mixed ย้อนการเปลี่ยนแปลง และคงสถานะการเปลี่ยนแปลงของ Source Code ไว้ที่สถานะ Working Directory หรือ Modified
* 	hard ย้อนการเปลี่ยนแปลงแบบลบทับการเปลี่ยนแปลงก่อนหน้าทั้งหมด คำสั่งนี้อันตรายเพราะมันจะทำให้ประวัติของ Commit ที่เก็บไว้ใน Repository หายไป จึงยังไม่เหมาะกับมือใหม่

`> $git reset --soft 4bcb295   #ย้อนกลับไปที่ Commit id 4bcb295`

`> $git reset --mixed develop  #ย้อนกลับไปที่ Branch develop`

## Git Merge
เป็นคำสั่งที่ใช้ในการรวม Branch หรือ Commit ทั้งสองเข้าด้วยกัน

ตัวอย่างเราจะอยู่ที่ Branch Master และต้องการ Merge Branch Feature เข้ามาทำงานร่วมด้วย การ Merge แบบ No Fast Forward จะเรียกอีกอย่างหนึ่งว่า 3-Way Merge

`> $git merge --no-ff feature  #รวม branch master กับ branch feature แบบ no fast forward`

`> $git merge feature  #รวม branch master กับ branch feature แบบ fast forward`

![](https://cdn-images-1.medium.com/max/1600/1*SjSWhbwhPqFUTlPL8IV2mg.png)

## Git Remote [เริ่มต้นทำงานกับ Git Hosting (Remote Repository)]
เพิ่ม URL ของ Remote Repository เข้าไปยังคุณสมบัติของ Git โดยชื่อว่า origin ส่วนใหญ่จะเป็นชื่อ Default ที่หลายๆ คนเข้าใจตรงกัน แต่เราก็สามารถตั้งชื่ออื่นๆ ได้

`> $git remote add origin <URL> #เพิ่ม Remote Repository ชื่อ origin`

`> $git remote add origin https://github.com/NewGame0/Android_HelloWorld.git `

`> $git remote set-url origin <New URL> #เพิ่ม Remote Repository ใหม่ชื่อ origin`

`> $git remote -v      #แสดง Remote Repository`

`> $git config --list  #แสดงคุณสมบัติต่างๆของ Git ซึ่งจะมี Remote Repository แสดงออกมาด้วย`

## Git Push
เป็นคำสั่งที่ใช้ส่งการเปลี่ยนแปลงของ Source Code ที่เก็บอยู่บน Local Repository ขึ้นไปยัง Remote Repository
#ส่งการเปลี่ยนแปลง Branch master ไปยัง Remote ที่ชื่อ origin

`> $git push origin master `

## Git Fetch
เป็นคำสั่งที่ใช้รับการเปลี่ยนแปลงของ Source Code ล่าสุดที่อยู่บน Remote Repository ลงมายัง Local Repository แต่ยังไม่ได้ทำการรวม Source Code (Merge)

`> $git fetch --all #รับการเปลี่ยนแปลงทุก Branch จาก Remote Repository`

`> $git fetch origin master #รับการเปลี่ยนแปลง Branch master จาก Remote Repository ที่ชื่อ origin`

## Git Pull [fetch + merge]
เป็นคำสั่งที่ใช้รับการเปลี่ยนแปลงของ Source Code ล่าสุดที่อยู่บน Remote Repository ลงมายัง Local Repository และทำการ Auto Merge

`> $git pull <remote> <branch>`

`> $git pull origin master`

## Git Clone
เป็นคำสั่งที่ใช้ดึงประวัติทั้งหมดบน Remote Repository ของเพื่อนร่วมทีม ของคนอื่นหรือของเราเองที่มีอยู่แล้วบน Git Hosting มาที่เครื่องของเรา คำสั่งนี้จะคล้ายๆ Git Init ที่ใช้สร้างระบบ Git ขึ้นมาตอนเริ่มต้น แต่เราจะได้ประวัติเดิมของ Repository มาด้วย ทำให้เราเริ่มพัฒนาต่อจากตรงจุดนี้ได้เลย

`> $git clone https://github.com/NewGame0/Android_HelloWorld.git`

คำสั่ง Git Clone นั้นจะ Checkout Branch หลักมาเป็น Master และดึง Tag ลงมาทั้งหมด

## Git Ignore [.gitignore]
Git Ignore ไม่ได้เป็นคำสั่งแต่เป็นคุณสมบัติของ Git โดยการเพิ่มไฟล์ที่ชื่อ .gitignore เข้าไปในระบบของ Git เพื่อทำการบอกให้ Git ไม่ต้องสนใจไฟล์หรือโฟลเดอร์นั้นๆ เช่นไฟล์หรือโฟลเดอร์ที่เป็น Output ของการ Build ใน Java (.class) ไฟล์ที่เป็นคุณสมบัติเฉพาะของ IDE หรือ Working Space ก็ไม่ควรแชร์ไปให้คนอื่นๆ ในทีม

`> $touch .gitignore #สร้างไฟล์ .gitignore`

`> $echo >> .gitignore "*.class" #เพิ่ม String เข้าไปในไฟล์ .gitignore เพื่อ ignore ไฟล์ .class ทั้งหมด และโฟลเดอร์ Debug, Build`

`> $echo >> .gitignore "/Debug"`

`> $echo >> .gitignore "/Build"`

`> $git add .gitignore #เพิ่มไฟล์ชื่อ .gitignore เข้าไปที่สถานะ Staged`

`> $git commit -m "Add .gitignore file"`

ในกรณีที่มีการเพิ่มไฟล์ที่ไม่ต้องการเข้าไปยังสถานะ Staged แล้ว และเพิ่มไฟล์ .gitignore เข้าไปทีหลัง สามารถใช้คำสั่งนี้เพื่อลบไฟล์หรือโฟล์เดอร์ที่ไม่ต้องการออกจากสถานะ Staged และ Commit Apply .gitignore เข้าไปอีกครั้ง

`> $git rm --cached <file name>`

`> $git rm --cached <path to file>`

`> $git rm --cached .class`

`> $git rm --cached Debug/*`

`> $git rm --cached Build/*`

`> $git rm -r --cashed *`

`> $git commit -am "apply .gitignore file"`

`> $git ls-files #แสดงไฟล์ที่ Track ไว้ในระบบของ Git ไฟล์ที่ ignore จะหายไปแม้จะยังอยู่ในโฟล์เดอร์`

## Git Tag
เป็นคำสั่งที่ใช้แสดงและสร้าง Tag ขึ้นที่จุด commit นั้น

`> $git tag         #แสดงแท็กทั้งหมด`

`> $git tag -n99    #แสดงแท็กทั้งหมดพร้อมข้อความ`

`> $git tag v1.0.0                   #สร้างแท็กชื่อ v1.0.0`

`> $git tag v1.0.1 -m "Tag Message"  #สร้างแท็กชื่อ v1.0.0 พร้อมระบุข้อความ`

`> $git tag --delete v1.0.0          #ลบแท็กชื่อ v1.0.0`

`> $git push origin <tag name> #ส่งแท็กขึ้นไปที่ Remote Repository `

`> $git push origin --tags     #ส่งแท็กทั้งหมดขึ้นไปที่ Remote Repository`

`> $git push --delete origin <tag name> #ลบแท็กที่ Remote Repository`

เรื่องของ Branch และ Tag นั้นมีความเกี่ยวข้องกับเรื่องของ Release Process ของการพัฒนาซอฟต์แวร์ ดั่งที่ได้กล่าวไปแล้ว ส่วนใหญ่แล้วการตั้งชื่อ Tag จะตรงกับเลขเวอร์ชั้นของซอฟต์แวร์ที่ Release, Deploy, หรือที่ส่งให้กับลูกค้า เช่น v1.12.4 (v.x.y.z)  

* 	v คือ บอกว่าเป็นเวอร์ชั่นอะไร
* 	x คือ Major เวอร์ชั่น
* 	y คือ Minor เวอร์ชั่น
* 	z คือ Patch เวอร์ชั้น

ส่วนข้อความภายใน Tag จะนิยมระบุ Date, Release to, New Feature?, Fix Bug? ...

## Git Clean
เป็นคำสั่งที่ใช้แสดงและลบ Source Code ที่อยู่ในสถานะ Untracked ออกจาก Working Directory

`> $git clean -n   #แสดง Source Code ที่อยู่ในสถานะ Untracked`

`> $git clean -df  #ลบ Source Code ที่อยู่ในสถานะ Untracked`

## Git Diff
เป็นคำสั่งที่ใช้แสดงความเปลี่ยนแปลงระหว่าง Working Directory ที่กำลังทำงานอยู่กับ Branch หรือ Commit Id ที่ระบุ

`> $git diff 82de188`

`> $git diff develop `

## Git Stash
เป็นคำสั่งที่ใช้ซ่อนการเปลี่ยนแปลงใน Working Directory ทำให้ Working Directory Clean นิยมใช้ก่อนคำสั่ง Git Pull

`> $git stash       #ซ่อนการเปลี่ยนแปลงลงใน stash `

`> $git stash list  #แสดงรายการการเปลี่ยนแปลงที่ซ่อนไว้`

`> $git stash show  #แสดงการเปลี่ยนแปลงล่าสุดที่ซ่อนไว้`

`> $git stash pop   #ดึงการเปลี่ยนแปลงล่าสุดมาออกมา merge กับ working directory `

## Git Reflog
เป็นคำสั่งที่ใช้แสดงและจัดการกับ Reference Log ของ Git Repository

ขอยกตัวอย่างการใช้งาน ผม(พลาด)ใช้คำสั่ง Git Reset -hard ย้อนกลับไป 3 commit ก่อนหน้า ทำให้ประวัติของ Commit ทั้ง 3 ก่อนหน้าที่จะย้อนมา หายไป ใช้คำสั่งตามด้านล่านนี้

`> $git reflog show #แสดง Reference Log ของ Git Repository`

`> $git reset HEAD@{1} #ย้อนกลับไปยัง head log ก่อนหน้า เท่านี้ก็จะได้ 3 commit กลับมาแล้ว`

## Git Help
เป็นคำสั่งที่ใช้ในการแสดงและอธิบายคำสั่งของ Git

`> $git help <command name>`

`> $git help merge `
