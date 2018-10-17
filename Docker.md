# Docker
##  Docker คืออะไร
Docker คือ engine ตัวหนึ่งที่มีการทำงานในลักษณะจำลองสภาพแวดล้อมขึ้นมาบนเครื่อง server เพื่อใช้ในการ run service ที่ต้องการ มีการทำงานคล้ายคลึงกับ Virtual Machine เช่น VMWare, VirtualBox, XEN, KVM แต่ข้อแตกต่างที่ชัดเจนคือ Virtual Machine ที่รู้จักกันก่อนหน้านี้นั้น เป็นการจำลองทั้ง OS เพื่อใช้งานและหากต้องการใช้งาน service ใดๆ จึงทำการติดตั้งเพิ่มเติมบน OS นั้นๆ แต่สำหรับ docker แล้วจะใช้ container ในการจำลองสภาพแวดล้อมขึ้นมา เพื่อใช้งานสำหรับ 1 service ที่ต้องการใช้งานเท่านั้น โดยไม่ต้องมีส่วนของ OS เข้าไปเกี่ยวข้องเหมือน Virtual Machines อื่นๆ 

Docker นั้น เป็นที่รู้จักกันอย่างแพร่หลายในช่วง 1-2 ปีที่ผ่านมานี้ เนื่องจากสามารถใช้งานได้อย่างสะดวกและตอบสนองความต้องการของ ผู้พัฒนาโปรแกรม (Developer) หรือ ผู้ดูแลระบบ (System admin)

##  Docker image คืออะไร
Docker image เป็นเหมือนตัวต้นแบบของ container ซึ่งภายในจะประกอบด้วย application ต่างๆ ที่มีการติดตั้งไว้เพื่อใช้งานสำหรับ service นั้นๆ รวมทั้งมีการ config ค่าต่างๆ ไว้เรียบร้อยแล้ว จากนั้นก็นำมาสร้างเป็น docker image บน registry เพื่อนำใช้งาน ทั้งนี้ผู้ใช้งานสามารถยังสร้าง docker image สำหรับใช้งานเองได้อีกด้วย

##  Docker container คืออะไร
Docker container สามารถมองได้เสมือนกล่อง ซึ่งนำ docker image มาติดตั้ง เพื่อให้สามารถใช้งาน service ที่ต้องการจาก image นั้นๆ ได้ โดยใน container แต่ละตัวจะมีการใช้งาน RAM, CPU, ไฟล์ config ต่างๆ เป็นของแต่ละ container เอง และยังสามารถสั่ง start, stop ได้ที่ container นั้นๆ อีกด้วย
* 	Docker engine สามารถใช้งานได้บนหลาย platform ทั้งบน Linux, Mac และ Windows
* 	Docker มีขนาดเล็ก สามารถใช้งาน และติดตั้งได้อย่างรวดเร็ว และสะดวกในการ start / stop หรือแม้แต่การย้ายไปใช้งานสำหรับเครื่อง server อื่นที่มีการ run docker engine ก็สามารถทำได้โดยไม่ซับซ้อน
* 	ผู้ใช้งาน docker ไม่จำเป็นต้องติดตั้ง OS อีกครั้งเพื่อติดตั้ง container รวมทั้งไม่จำเป็นต้อง config เพิ่มเติมในส่วนที่ไม่จำเป็นอีกด้วย
* 	Docker มีความต้องการในการใช้ CPU, RAM และพื้นที่น้อยกว่า Virtual Machine ทั้งนี้ในทรัพยากรที่มีเท่ากัน docker สามารถใช้งาน container ได้มากกว่า Virtual Machine
* 	เนื่องจากผู้ใช้งาน สามารถสร้าง docker image ได้เอง จาก dockerfile ดังนั้นการใช้งาน docker ยังช่วยลดปัญหาสภาพแวดล้อมที่ต่างกัน ที่มักพบเมื่อบาง application สามารถทำงานได้บน development server แต่ไม่สามารถใช้งานบน production server ได้
* 	Docker ยังมี docker registry ซึ้งผู้ใช้งานสามารถเลือก pull image ต่างๆ ที่มีการสร้างไว้ให้แล้วมาใช้งาน โดยมี Docker Hub เป็น registry หลักในการเรียกใช้ image

## COMAND เบื้องต้นที่ควรทราบ
* port       List port mappings or a specific mapping for the container
* images   แสดงรายละเอียดของ image ที่มีบนเครื่อง server
* ps         แสดงรายละเอียดของ container ที่มีการ start การทำงาน
* pull       ดึง image จาก registry มาใช้งาน
* port      กำหนด port การเชื่อมต่อ ระหว่าง container และเครื่อง server
* search   ตรวจสอบหา image ที่ต้องการใช้งานจาก docker hub
* start      สั่งให้ container เริ่มทำงาน
* stop      สั่งให้ container หยุดทำงาน
* run       ใช้ในการสร้าง container ใหม่ กรณีที่ยัง ไม่มี docker image นั้นๆ บนเครื่อง server คำสั่งนี้จะ pull image ลงมายัง
            เครื่องโดยอัตโนมัติ
* rm        ลบ container ที่ไม่ต้องการใช้งาน
* rmi       ลบ image ที่ไม่ต้องการใช้งาน

## Docker Compose
Docker Compose สามารถรันหลาย Container ให้ทำงานพร้อมกันด้วยคำสั่งเดียว และง่ายกว่ามานั่งเขียน Bash(Batch) Script(File) เกิดจากความต้องการ ในการนำคำสั่งต่างๆ ของ Docker มาทำงาน พร้อมๆกันโดยมาเขียนในรูปแบบ yaml(yml) หรือที่อาจจะเรียกว่า Configuration File ที่อ่านง่ายกว่าที่จะเขียน bash script ยาวๆ และดูแลได้ยากกว่า

ข้อดีของ Docker Compose นั่นก็คือ เราสามารถ Start / Stop / Restart / Log / Build Docker Container ได้โดยใช้คำสั่งบรรทัดเดียว และทำได้หลาย Container พร้อมๆกัน อาจถูกรวมมองเป็น Service ได้เลยแต่ไม่ใช่ Docker Service ใน Swarm คือถ้าจะใช้ Docker ในการพัฒนา Software แบบ DevOps แล้ว Docker Compose เป็นเครื่องมือที่สำคัญมากๆ เพราะเอาข้อดีของ Docker มาทำให้มันสามารถทำงานได้เพียงเขียนคำสั่งไม่กี่คำสั่ง แต่บางคนอาจบอกว่าใช้ Bash Script ก็แก้ปัญหาได้แล้ว แต่ว่าใช้นานในการแก้อยู่เหมือนกัน

ดังนั้นจึงเป็นที่มาของ Docker Compose และ Logo ที่เป็นรูป Octopus ที่มีหลายมือ ช่วยกันสั่ง Container ให้ทำงานพร้อมๆกัน ตามรูปเจ้าปลาหมึกยักที่หยิบ Container ขึ้นมา

หน้าตาของ Docker Compose file (docker-compose.yml) คือ Default File ที่ Docker Compose จะเรียกใช้ตอนเรียกคำสั่ง docker-compose . ถูกเรียกใช้งาน ปัจจุบันคำสั่งของ Docker-compose อยู่ที่ Version 2
