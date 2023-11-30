# 2. ทดลองสร้างคอนเทนเนอร์ด้วยตนเอง
ในเพจนี้เราจะทดลองสร้างคอนเทนเนอร์เพื่อศึกษาด้วยตนเอง ตามขั้นตอนที่เผยแพร่ใน 
<a href="https://www.youtube.com/watch?v=sK5i-N34im8&t=2923s">Youtube Presentation ของ Jérôme Petazzoni</a>
วัตถุประสงค์ของการทดลองนี้คือการศึกษาคำสั่งพื้นฐานที่เกี่ยวข้องกับการจัดการทรัพยากรในระบบลินุกซ์ และเรียนรู้เนมสเปซ (namespace) จากยูทูปข้างต้น วิทยากร (Jérôme Petazzoni) แนะนำให้ผู้อ่านใช้ซอฟต์แวร์คอนเทนเนอร์ เช่น ระบบด็อกเกอร์ หรือระบบอื่น ถ้าผู้อ่านต้องการนำคอนเทนเนอร์ไปใช้งานจริง วิธีการสร้างคอนเทนเนอร์ที่วิทยากรที่นำเสนอเป็นไปเพื่อการศึกษาเท่านั้น 
<p>
ในการทดลองนี้ ผู้เขียนจะปรับตำอธิบายจากยูทูปข้างต้น ตามสภาพแวดล้อมของเครื่องที่ใช้สำหรับทำการทดลอง สมมุติว่าผู้อ่านกำลังทำการทดลองนี้และผู้อ่านได้ล็อกอินเข้าใช้งานเครื่องคอมพิวเตอร์ชื่อ host01 ภายใต้บัญชีผู้ใช้ชื่อ openstack และเครื่อง host01 ได้รับการติดตั้งระบบปฏิบัติการลินุกซ์ชนิด Ubuntu 20.04 
<p>
<h2>1. สร้างไดเรกทอรี่ สำหรับเก็บอิมเมจสำหรับคอนเทนเนอร์ และเทมเพลตอิมเมจ</h2>
<p>
<pre>
openstack@host01:~$ sudo su
root@host01:/home/openstack# mount --make-private /
root@host01:/home/openstack# mkdir -p images containers
root@host01:/home/openstack# ls
containers  images
</pre>
<p>
ผู้อ่านสามารถศึกษาเกี่ยวกับ mount --make-private ได้ที่ <a href="https://github.com/kasidit/notes-on-distributed-computing/wiki/1.-%E0%B9%80%E0%B8%A3%E0%B8%B5%E0%B8%A2%E0%B8%99%E0%B8%A3%E0%B8%B9%E0%B9%89-mount--bind-%E0%B9%81%E0%B8%A5%E0%B8%B0-mount--make-private-%E0%B9%81%E0%B8%A5%E0%B8%B0-mount----move">บทความนี้</a>
<p>
<h2>2. ใช้ด็อกเกอร์ดาวน์โหลดและสร้างเทมเพลตอิมเมจ</h2>
<p>
<pre>
root@host01:/home/openstack# mkdir images/alpine
root@host01:/home/openstack# sudo apt install containerd
... snip ...
root@host01:/home/openstack# apt install docker.io
... snip ...
root@host01:/home/openstack# CID=$(docker run -d alpine true)
Unable to find image 'alpine:latest' locally
latest: Pulling from library/alpine
a0d0a0d46f8b: Pulling fs layer
a0d0a0d46f8b: Verifying Checksum
a0d0a0d46f8b: Download complete
a0d0a0d46f8b: Pull complete
Digest: sha256:e1c082e3d3c45cccac829840a25941e679c25d438cc8412c2fa221cf1a824e6a
Status: Downloaded newer image for alpine:latest
root@host01:/home/openstack# echo $CID
0b80e2be6ae20a90b4d07904fb2c93d0f175b28f9d0d31e5efae647198a1544a
root@host01:/home/openstack# ls images
alpine
root@host01:/home/openstack# ls images/alpine
root@host01:/home/openstack#
</pre>
<p>
<b>เริ่มไซด์ไลนด์:</b> ผู้อ่านสามารถสำรวจอิมเมจและคอนเทนเนอร์ที่ด็อกเกอร์สร้างได้ดังนี้
<pre>
# ls /var/lib/docker/containers
0b80e2be6ae20a90b4d07904fb2c93d0f175b28f9d0d31e5efae647198a1544a
# ls /var/lib/docker/overlay2
3682c019d6ea1733ca68c1a517530311fbff7cd4fd00d94de724ede3309bad0e
b7c253d6681f9efb8f9f318dfdcfbf7ae95459666c17309fd75d8bed13e41374
b7c253d6681f9efb8f9f318dfdcfbf7ae95459666c17309fd75d8bed13e41374-init
l
#
</pre>
<p>
<b>จบไซด์ไลนด์:</b>
<p>
ผู้อ่านจะคัดลอกเนื้อหาของ alpine ลินุกซ์ จากด็อกเกอร์มาไว้ที่ไดเรกทอรี่ images/alpine
<p>
<pre>
root@host01:/home/openstack# docker export $CID | tar -C images/alpine/ -xf-
root@host01:/home/openstack# ls images/alpine/
bin  dev  etc  home  lib  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@host01:/home/openstack# cp -R images/alpine/ containers/mybox
root@host01:/home/openstack# ls containers/mybox
bin  dev  etc  home  lib  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@host01:/home/openstack# 
root@host01:/home/openstack# echo "MYBOX" > containers/mybox/MYBOX.txt
root@host01:/home/openstack# ls containers/mybox
bin  dev  etc  home  lib  media  mnt  MYBOX.txt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@host01:/home/openstack#
</pre>
<p>
<p>
<h2>3. สร้างเนมสเปซสำหรับคอนเทนเนอร์</h2>
<p>
<pre>
root@host01:/home/openstack# unshare --mount --uts --ipc --net --pid --fork bash
root@host01:/home/openstack# hostname mybox
root@host01:/home/openstack# exec bash
root@<b>mybox</b>:/home/openstack# 
</pre>
<p>
<h2>4. สร้างเม้าท์พ๊อยต์และรูทไดเรกทอรี่สำหรับคอนเทนเนอร์</h2>
<p>
<pre>
root@mybox:/home/openstack# cd /
root@mybox:/# mount --bind /home/openstack/containers/mybox /home/openstack/containers/mybox
root@mybox:/# mount --move /home/openstack/containers/mybox /home/openstack/
root@mybox:/# cd /home/openstack/
root@mybox:/home/openstack# ls
bin  dev  etc  home  lib  media  mnt  MYBOX.txt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
root@mybox:/home/openstack# mkdir oldroot
root@mybox:/home/openstack# pivot_root . oldroot
root@mybox:/home/openstack# ls
bash: /usr/bin/ls: No such file or directory
root@mybox:/home/openstack# bin/ls
MYBOX.txt  dev        home       media      oldroot    proc       run        srv        tmp        var
bin        etc        lib        mnt        opt        root       sbin       sys        usr
root@mybox:/home/openstack# exec chroot . bin/sh
/ # 
</pre>
<p>
ผู้อ่านสามารถศึกษาเกี่ยวกับ mount --bind และ mount --move ได้ที่ <a href="https://github.com/kasidit/notes-on-distributed-computing/wiki/1.-%E0%B9%80%E0%B8%A3%E0%B8%B5%E0%B8%A2%E0%B8%99%E0%B8%A3%E0%B8%B9%E0%B9%89-mount--bind-%E0%B9%81%E0%B8%A5%E0%B8%B0-mount--make-private-%E0%B9%81%E0%B8%A5%E0%B8%B0-mount----move">บทความนี้</a> และศึกษาข้อมูลเบื้องต้นเกี่ยวกับคำสั่ง pivot_root ได้ที่ <a href="https://github.com/kasidit/notes-on-distributed-computing/wiki/2.-การสร้างรูทใหม่ในเม้าท์เนมสเปซด้วยคำสั่ง-pivot_root">บทความนี้</a>
<p>
<h2>5. ปรับสภาพแวดล้อมภายในคอนเทนเนอร์</h2>
<p>
<pre>
/ # ls
MYBOX.txt  dev        home       media      oldroot    proc       run        srv        tmp        var
bin        etc        lib        mnt        opt        root       sbin       sys        usr
/ # ps
PID   USER     TIME  COMMAND
/ # mount -t proc none /proc
/ # ps
PID   USER     TIME  COMMAND
    1 root      0:00 bin/sh
   25 root      0:00 ps
/ # mount
/dev/sda2 on /oldroot type ext4 (rw,relatime)
udev on /oldroot/dev type devtmpfs (rw,nosuid,noexec,relatime,size=4032252k,nr_inodes=1008063,mode=755)
devpts on /oldroot/dev/pts type devpts (rw,nosuid,noexec,relatime,gid=5,mode=620,ptmxmode=000)
tmpfs on /oldroot/dev/shm type tmpfs (rw,nosuid,nodev)
hugetlbfs on /oldroot/dev/hugepages type hugetlbfs (rw,relatime,pagesize=2M)
... snip ...
... snip ...
... snip ...
/dev/loop7 on /oldroot/snap/lxd/21803 type squashfs (ro,nodev,relatime)
/dev/sda2 on /oldroot/var/lib/docker type ext4 (rw,relatime)
/dev/sda2 on / type ext4 (rw,relatime)
none on /proc type proc (rw,relatime)
/ # 
/ # umount -a
umount: can't unmount /: Resource busy
umount: can't unmount /oldroot: Resource busy
/ # mount
mount: no /proc/mounts
/ # mount -t proc none /proc
/ # mount 
/dev/sda2 on /oldroot type ext4 (rw,relatime)
/dev/sda2 on / type ext4 (rw,relatime)
none on /proc type proc (rw,relatime)
/ # umount -l /oldroot
/ # mount
/dev/sda2 on / type ext4 (rw,relatime)
none on /proc type proc (rw,relatime)
/ # 
</pre>
<p>
<h2>6. เชื่อมต่อโฮสกับเน็ตเวิร์คเนมสเปซด้วย veth</h2>
<p>
ให้ผู้อ่านเปิดเทอร์มินอลแล้วล็อกอินเข้าสู่เครื่อง host01
<p>
<pre>
openstack@host01:~$ pidof unshare
5662
openstack@host01:~$ CID=5662
openstack@host01:~$ sudo ip link add name vethH type veth peer name vethC
openstack@host01:~$ sudo ip link set vethC netns $CID
openstack@host01:~$ sudo ip link set dev vethH up
openstack@host01:~$ sudo ip addr add 10.90.0.2/24 dev vethH
</pre>
<p>
ให้ผู้อ่านกลับไปที่เทอร์มินอลของคอนเทนเนอร์ mybox
<p>
<pre>
/ # ifconfig -a
lo        Link encap:Local Loopback  
          LOOPBACK  MTU:65536  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
vethC     Link encap:Ethernet  HWaddr FA:F6:4C:7A:6F:14  
          BROADCAST MULTICAST  MTU:1500  Metric:1
          RX packets:0 errors:0 dropped:0 overruns:0 frame:0
          TX packets:0 errors:0 dropped:0 overruns:0 carrier:0
          collisions:0 txqueuelen:1000 
          RX bytes:0 (0.0 B)  TX bytes:0 (0.0 B)
/ # ip link set lo up
/ # ip link set vethC name eth0 up
/ # ip addr add 10.90.0.3/24 dev eth0
/ # ping 10.90.0.2
PING 10.90.0.2 (10.90.0.2): 56 data bytes
64 bytes from 10.90.0.2: seq=0 ttl=64 time=0.399 ms
64 bytes from 10.90.0.2: seq=1 ttl=64 time=0.096 ms
64 bytes from 10.90.0.2: seq=2 ttl=64 time=0.096 ms
^C
--- 10.90.0.2 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 0.096/0.197/0.399 ms
/ # 
</pre>
<p>
<p>
ให้ผู้อ่านกลับไปที่เทอร์มินอลของเครื่อง host01
<p>
<pre>
openstack@host01:~$ ping 10.90.0.3
PING 10.90.0.3 (10.90.0.3) 56(84) bytes of data.
64 bytes from 10.90.0.3: icmp_seq=1 ttl=64 time=0.186 ms
64 bytes from 10.90.0.3: icmp_seq=2 ttl=64 time=0.056 ms
64 bytes from 10.90.0.3: icmp_seq=3 ttl=64 time=0.056 ms
^C
--- 10.90.0.3 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2043ms
rtt min/avg/max/mdev = 0.056/0.099/0.186/0.061 ms
openstack@host01:~$ 
</pre>
<p>
<p>
<h2>6.5 เชื่อมต่อ container เข้ากับ Linux bridge network</h2>
<p>
<p>
ในกรณีที่เครื่องโฮสต์มี bridge-utils แพคเกจติดตั้งอยู่แล้วและ สมมุติว่ามีการสร้าง bridge br0 ขึ้น แล้วผู้อ่านได้กำหนดค่า 
/etc/netplan/00-installer-config.yaml ให้เป็น 
<pre>
network:
  ethernets:
    ens3:
      dhcp4: false
  bridges:
    br0:
      interfaces: [ ens3 ]
      parameters:
        stp: true
        forward-delay: 0
      addresses:
      - 172.16.200.2/16
      gateway4: 172.16.0.1
      nameservers:
        addresses:
        - 8.8.8.8
        search:
        - tu.ac.th
  version: 2
</pre>
ซึ่งเราจะสมมุติให้เครื่องโฮสต์มี IP คือ 172.16.200.2 อยู่ใน subnet 172.16.0.0/16 และมี gateway คือ 172.16.0.1 และบนเครื่องมี linux bridge ได้แก่
<pre>
$ brctl show
bridge name	bridge id		STP enabled	interfaces
br0		8000.003377700101	yes		ens3
docker0		8000.0242651a6020	no		
$
</pre>
<p>
ในตอนนี้เราจะเชื่อมต่อคอนเทนเนอร์ที่สร้างขึ้นเข้ากับ bridge br0 และกำหนดค่า IP address ของคอนเทนเนอร์ให้เป็น 172.16.201.1/16 
นอกจากนั้น เราจะกำหนดค่าทุกอย่างจากบนเครื่องโฮสต์ และใช้คำสั่ง ip netns และ ip -n เพื่อกำหนดค่าของ network namespace ในคอนเทนเนอร์ที่สร้างขึ้นก่อนหน้า 
<p>
ในอันดับแรกเราจะตั้งชื่อของ network namespace ของคอนเทนเนอร์ mybox ว่า myboxc และกำหนดค่าอื่นๆเพื่อสร้าง veth คู่หนึ่งได้แก่ 
vethBrH และ vethBrC ซึ่งเราจะต่อ vethBrC เข้ากับคอนเทนเนอร์ mybox และต่อ vethBrH เข้ากับเครื่องโฮสต์ และกำหนดค่า IP ชั่วคราวให้ทั้งสอง
และทดสอบว่าทั้งสอง ping กันได้ แล้วลบค่า IP ชั่วคราวของทั้งสอง veth Interfaces ออก 
โดยใช้คำสั่งต่อไปนี้ (ขอให้สังเกตุว่าออกคำสั่งบนเครื่องโฮสต์ทั้งสิ้น)
<pre>
$ pidof unshare
9014
$ CID=9014
$ sudo ip netns attach myboxc $CID
$ ip netns show
myboxc
$ sudo ip link add name vethBrH type veth peer name vethBrC
$ sudo ip link set vethBrC netns myboxc
$ sudo ip link set dev vethBrH up
$ sudo ip addr add 10.80.0.2/24 dev vethBrH
$ 
$ sudo ip netns exec myboxc ip addr add 10.80.0.1/24 dev vethBrC 
$ sudo ip netns exec myboxc ip link set dev vethBrC up
$ sudo ip netns exec myboxc ping 10.80.0.2
PING 10.80.0.2 (10.80.0.2) 56(84) bytes of data.
64 bytes from 10.80.0.2: icmp_seq=1 ttl=64 time=0.263 ms
64 bytes from 10.80.0.2: icmp_seq=2 ttl=64 time=0.079 ms
^C
--- 10.80.0.2 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1011ms
rtt min/avg/max/mdev = 0.079/0.171/0.263/0.092 ms
$ 
$ sudo ip netns exec myboxc ip addr del 10.80.0.1/24 dev vethBrC
$ sudo ip addr del 10.80.0.2/24 dev vethBrH
</pre>
<p>
ในอันดับถัดไปเราจะเชื่อมต่อ vethBrH เข้ากับ br0 และกำหนดค่า IP ของคอนเทนเนอร์ mybox ให้เป็น 172.16.201.1/16 
<pre>
$ brctl show
bridge name	bridge id		STP enabled	interfaces
br0		8000.003377700101	yes		ens3
docker0		8000.0242651a6020	no		
$ 
$ sudo ip link set vethBrH master br0
$ brctl show
bridge name	bridge id		STP enabled	interfaces
br0		8000.003377700101	yes		ens3
							vethBrH
docker0		8000.0242651a6020	no		
$ sudo ip link set dev vethBrH up
$ sudo ip -n myboxc addr add 172.16.201.1/16 dev vethBrC 
$ sudo ip -n myboxc link set vethBrC up
</pre>
<p>
หลังจากนั้นเมื่อ ลอง ping IP ของเครื่องโฮสต์คือ 172.16.200.1 จากในคอนเทนเนอร์ (IP 172.16.201.1) จะพบว่า ping ได้ 
แต่จะไม่สามารถ ping จากในคอนเทนเนอร์ไปที่ gateway หรือ 172.16.0.1 ได้
<pre>
$ sudo ip netns exec myboxc ping 172.16.200.1
PING 172.16.200.1 (172.16.200.1) 56(84) bytes of data.
64 bytes from 172.16.200.1: icmp_seq=1 ttl=64 time=0.213 ms
64 bytes from 172.16.200.1: icmp_seq=2 ttl=64 time=0.096 ms
64 bytes from 172.16.200.1: icmp_seq=3 ttl=64 time=0.093 ms
^C
--- 172.16.200.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2038ms
rtt min/avg/max/mdev = 0.093/0.134/0.213/0.055 ms
$
$ sudo ip netns exec myboxc ping 172.16.0.1
PING 172.16.0.1 (172.16.0.1) 56(84) bytes of data.
^C
--- 172.16.0.1 ping statistics ---
4 packets transmitted, 0 received, 100% packet loss, time 3078ms
$ 
</pre>
<p>
ในอันดับถัดไป เราจะกำหนดค่า routing table ในคอนเทนเนอร์ โดยกำหนดค่า default gateway ใน routing table ของ 
network namespace ของคอนเทนเนอร์ mybox 
<pre>
$ sudo ip netns exec myboxc route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
172.16.0.0      0.0.0.0         255.255.0.0     U     0      0        0 vethBrC
ubuntu@vm01:~$ sudo ip netns exec myboxc ip route add default dev vethBrC via 172.16.0.1
ubuntu@vm01:~$ 
$ sudo ip netns exec myboxc route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
default         172.16.0.1      0.0.0.0         UG    0      0        0 vethBrC
172.16.0.0      0.0.0.0         255.255.0.0     U     0      0        0 vethBrC
$ 
</pre>
<p>
แต่อย่างไรก็ดี ก็ยังพบปัญหาที่ไม่สามารถ ping ไปยัง gateway ได้เหมือนเดิม 
<pre>
$ sudo ip netns exec myboxc ping 172.16.0.1
PING 172.16.0.1 (172.16.0.1) 56(84) bytes of data.
^C
--- 172.16.0.1 ping statistics ---
3 packets transmitted, 0 received, 100% packet loss, time 2051ms
$
</pre>
<p>
จาก <href a="https://serverfault.com/questions/1109293/ubuntu-22-04-netns-with-veth-connected-to-bridge-unable-to-ping-gateway">serverfault</a> มีผู้ค้นพบว่า การติดตั้ง docker ส่งผลกระทบคือ docker ได้ปิดไม่ให้มีการ forward packet ใน IPTABLE rules หรือกล่าวอีกอย่างคือกำหนดค่า firewall ของเครื่องโฮสต์ไม่ให้ส่งต่อแพคเก็ตออก ผู้อ่านสามารถเช็คได้โดยใช้คำสั่ง sudo iptables --list 
<p>
<pre>
$ sudo iptables --list
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         

Chain FORWARD (policy DROP) 
target     prot opt source               destination         
DOCKER-USER  all  --  anywhere             anywhere            
DOCKER-ISOLATION-STAGE-1  all  --  anywhere             anywhere            
ACCEPT     all  --  anywhere             anywhere             ctstate RELATED,ESTABLISHED
DOCKER     all  --  anywhere             anywhere            
ACCEPT     all  --  anywhere             anywhere            
ACCEPT     all  --  anywhere             anywhere            

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         

Chain DOCKER (1 references)
target     prot opt source               destination         

Chain DOCKER-ISOLATION-STAGE-1 (1 references)
target     prot opt source               destination         
DOCKER-ISOLATION-STAGE-2  all  --  anywhere             anywhere            
RETURN     all  --  anywhere             anywhere            

Chain DOCKER-ISOLATION-STAGE-2 (1 references)
target     prot opt source               destination         
DROP       all  --  anywhere             anywhere            
RETURN     all  --  anywhere             anywhere            

Chain DOCKER-USER (1 references)
target     prot opt source               destination         
RETURN     all  --  anywhere             anywhere
$
</pre>
<p>
ซึ่งจะต้องเปลี่ยนกฏ iptables ให้ ACCEPT FORWARD แพคเกต และจะพบว่าสามารถ ping จากคอนเทนเนอร์ไปยัง IP อื่นที่อยู่ใน subnet เดียวกัน หรือติดต่อกับ internet ผ่าน gateway 172.16.0.1 ได้ตามปกติ
<p>
<pre>
$ sudo iptables --policy FORWARD ACCEPT
$ iptables --list
Fatal: can't open lock file /run/xtables.lock: Permission denied
ubuntu@vm01:~$ sudo iptables --list
Chain INPUT (policy ACCEPT)
target     prot opt source               destination         

Chain FORWARD (policy ACCEPT)
target     prot opt source               destination         
DOCKER-USER  all  --  anywhere             anywhere            
DOCKER-ISOLATION-STAGE-1  all  --  anywhere             anywhere            
ACCEPT     all  --  anywhere             anywhere             ctstate RELATED,ESTABLISHED
DOCKER     all  --  anywhere             anywhere            
ACCEPT     all  --  anywhere             anywhere            
ACCEPT     all  --  anywhere             anywhere            

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination         

Chain DOCKER (1 references)
target     prot opt source               destination         

Chain DOCKER-ISOLATION-STAGE-1 (1 references)
target     prot opt source               destination         
DOCKER-ISOLATION-STAGE-2  all  --  anywhere             anywhere            
RETURN     all  --  anywhere             anywhere            

Chain DOCKER-ISOLATION-STAGE-2 (1 references)
target     prot opt source               destination         
DROP       all  --  anywhere             anywhere            
RETURN     all  --  anywhere             anywhere            

Chain DOCKER-USER (1 references)
target     prot opt source               destination         
RETURN     all  --  anywhere             anywhere            
$ 
$ sudo ip netns exec myboxc ping 172.16.0.1
PING 172.16.0.1 (172.16.0.1) 56(84) bytes of data.
64 bytes from 172.16.0.1: icmp_seq=1 ttl=64 time=0.590 ms
64 bytes from 172.16.0.1: icmp_seq=2 ttl=64 time=0.671 ms
64 bytes from 172.16.0.1: icmp_seq=3 ttl=64 time=0.697 ms
^C
--- 172.16.0.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2039ms
rtt min/avg/max/mdev = 0.590/0.652/0.697/0.045 ms
$ 
</pre>
<p> 
ถ้าผู้อ่านจะลองเปลี่ยนไปลองจากภายใน bash shell ของ Toy คอนเทนเนอร์ก็ทำได้เช่นกัน 
<pre>
/ # route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
default         172.16.0.1      0.0.0.0         UG    0      0        0 vethBrC
172.16.0.0      *               255.255.0.0     U     0      0        0 vethBrC
/ # 
/ # ping 172.16.0.12
PING 172.16.0.12 (172.16.0.12): 56 data bytes
64 bytes from 172.16.0.12: seq=0 ttl=64 time=1.401 ms
64 bytes from 172.16.0.12: seq=1 ttl=64 time=0.499 ms
^C
--- 172.16.0.12 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.499/0.950/1.401 ms
/ # 
/ # ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8): 56 data bytes
64 bytes from 8.8.8.8: seq=0 ttl=105 time=22.902 ms
64 bytes from 8.8.8.8: seq=1 ttl=105 time=22.778 ms
^C
--- 8.8.8.8 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 22.778/22.840/22.902 ms
/ # 
</pre>
<p>
ในอันดับ ถัดไปจะเป็นการเชื่อมต่อไปยัง virtual network อีกแบบหนึ่ง ขอให้นึกว่าย้อนกลับไปยังตอนที่ 6 แล้วต่อด้วยตอนที่ 7 เลย
<p>
<p>
<h2>7. ติดตั้ง openvswitch สร้าง bridge ชื่อ ovsbr0 สร้าง gw1 และเชื่อมต่อ vethH เข้ากับ ovsbr0</h2>
<p>
<p>
ให้ผู้อ่านปฏิบัติงานต่อที่เทอร์มินอลของเครื่อง host01
<p>
<pre>
openstack@host01:~$ sudo apt update
openstack@host01:~$ sudo apt install openvswitch-switch
openstack@host01:~$ sudo ovs-vsctl add-br ovsbr0
openstack@host01:~$ sudo ovs-vsctl add-port ovsbr0 gw1 -- set interface gw1 type=internal
openstack@host01:~$ sudo ip address add 10.90.0.1/24 dev gw1
openstack@host01:~$ sudo ip link set gw1 up
openstack@host01:~$ sudo ovs-vsctl show
44dc88be-1846-4a9f-93b4-c2586d5646f4
    Bridge ovsbr0
        Port ovsbr0
            Interface ovsbr0
                type: internal
        Port gw1
            Interface gw1
                type: internal
    ovs_version: "2.13.3"
openstack@host01:~$ sudo ip addr del 10.90.0.2/24 dev vethH
openstack@host01:~$ sudo ip link set vethH nomaster
openstack@host01:~$ sudo ovs-vsctl add-port ovsbr0 vethH
openstack@host01:~$ sudo ovs-vsctl show
44dc88be-1846-4a9f-93b4-c2586d5646f4
    Bridge ovsbr0
        Port vethH
            Interface vethH
        Port ovsbr0
            Interface ovsbr0
                type: internal
        Port gw1
            Interface gw1
                type: internal
    ovs_version: "2.13.3"
openstack@host01:~$ ping 10.90.0.3
PING 10.90.0.3 (10.90.0.3) 56(84) bytes of data.
64 bytes from 10.90.0.3: icmp_seq=1 ttl=64 time=1.56 ms
64 bytes from 10.90.0.3: icmp_seq=2 ttl=64 time=0.067 ms
64 bytes from 10.90.0.3: icmp_seq=3 ttl=64 time=0.068 ms
^C
--- 10.90.0.3 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2015ms
rtt min/avg/max/mdev = 0.067/0.564/1.557/0.702 ms
</pre>
<p>
<p>
<h2>8. กำหนดกฏ iptable ให้ทำ NAT จาก 10.90.0.0/24 ออกสู่อินเตอร์เน็ต</h2>
<p>
<p>
ให้ผู้อ่านปฏิบัติงานต่อที่เทอร์มินอลของเครื่อง host01
<p>
<pre>
openstack@host01:~$ sudo sysctl -w net.ipv4.ip_forward=1
net.ipv4.ip_forward = 1
openstack@host01:~$ sysctl net.ipv4.ip_forward
net.ipv4.ip_forward = 1
openstack@host01:~$ sudo iptables -t nat -A POSTROUTING -s 10.90.0.0/24 -o ens3 -j MASQUERADE
openstack@host01:~$ sudo iptables -F
openstack@host01:~$ sudo iptables -P FORWARD ACCEPT
openstack@host01:~$ 
</pre>
<p>
<p>
<h2>9. กำหนด routing table และ dns server ในคอนเทนเนอร์</h2>
<p>
<p>
ให้ผู้อ่านกลับไปที่เทอร์มินอลของคอนเทนเนอร์ mybox
<p>
<p>
<pre>
/ # ping 10.90.0.1
PING 10.90.0.1 (10.90.0.1): 56 data bytes
64 bytes from 10.90.0.1: seq=0 ttl=64 time=1.471 ms
64 bytes from 10.90.0.1: seq=1 ttl=64 time=0.147 ms
^C
--- 10.90.0.1 ping statistics ---
2 packets transmitted, 2 packets received, 0% packet loss
round-trip min/avg/max = 0.147/0.809/1.471 ms
/ # 
/ # ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8): 56 data bytes
ping: sendto: Network unreachable
/ # 
/ # route 
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
10.90.0.0       *               255.255.255.0   U     0      0        0 eth0
/ # 
/ # ip route add default via 10.90.0.1
/ # route
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
default         10.90.0.1       0.0.0.0         UG    0      0        0 eth0
10.90.0.0       *               255.255.255.0   U     0      0        0 eth0
/ # 
/ # ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8): 56 data bytes
64 bytes from 8.8.8.8: seq=0 ttl=107 time=21.764 ms
64 bytes from 8.8.8.8: seq=1 ttl=107 time=20.500 ms
64 bytes from 8.8.8.8: seq=2 ttl=107 time=20.601 ms
^C
--- 8.8.8.8 ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 20.500/20.955/21.764 ms
/ # 
/ # cat /etc/resolv.conf
/ # echo "nameserver 8.8.8.8" > /etc/resolv.conf
/ # cat /etc/resolv.conf
nameserver 8.8.8.8
/ # ping www.google.com
PING www.google.com (172.217.25.196): 56 data bytes
64 bytes from 172.217.25.196: seq=0 ttl=108 time=22.456 ms
64 bytes from 172.217.25.196: seq=1 ttl=108 time=22.698 ms
64 bytes from 172.217.25.196: seq=2 ttl=108 time=22.125 ms
^C
--- www.google.com ping statistics ---
3 packets transmitted, 3 packets received, 0% packet loss
round-trip min/avg/max = 22.125/22.426/22.698 ms
/ #
</pre>
<p>
<p>
<h2>10. ใช้ติดตั้ง apk ติดตั้ง bash และใช้งาน bash ในคอนเทนเนอร์</h2>
<p>
<p>
ให้ผู้อ่านปฏิบัติงานต่อที่เทอร์มินอลของคอนเทนเนอร์ mybox ในตอนนี้ผู้อ่านจะสร้างสภาพแวดล้อมภายในคอนเทนเนอร์ให้เหมือนกับเป็นคอมพิวเตอร์เสมือนเครื่องหนึ่ง
<p>
<p>
<pre>
/ # apk update
fetch https://dl-cdn.alpinelinux.org/alpine/v3.14/main/x86_64/APKINDEX.tar.gz
fetch https://dl-cdn.alpinelinux.org/alpine/v3.14/community/x86_64/APKINDEX.tar.gz
v3.14.2-119-g9c4e1aa60c [https://dl-cdn.alpinelinux.org/alpine/v3.14/main]
v3.14.2-118-g9c59b49855 [https://dl-cdn.alpinelinux.org/alpine/v3.14/community]
OK: 14943 distinct packages available
/ # apk upgrade
(1/1) Upgrading alpine-keys (2.3-r1 -> 2.4-r0)
OK: 6 MiB in 14 packages
/ # apk add bash
(1/4) Installing ncurses-terminfo-base (6.2_p20210612-r0)
(2/4) Installing ncurses-libs (6.2_p20210612-r0)
(3/4) Installing readline (8.1.0-r0)
(4/4) Installing bash (5.1.4-r0)
Executing bash-5.1.4-r0.post-install
Executing busybox-1.33.1-r3.trigger
OK: 8 MiB in 18 packages
/ # 
/ # exec bash
bash-5.1# 
bash-5.1# pwd
/
bash-5.1# cd 
bash-5.1# pwd
/root
bash-5.1# echo "PS1='\u@\h:\w\$ '" > .bashrc 
bash-5.1# cat .bashrc
PS1='\u@\h:\w$ '
bash-5.1# 
bash-5.1# exec bash
root@mybox:~$ 
root@mybox:~$ 
root@mybox:~$ cd /
root@mybox:/$ ls
MYBOX.txt  dev        home       media      oldroot    proc       run        srv        tmp        var
bin        etc        lib        mnt        opt        root       sbin       sys        usr
root@mybox:/$ 
</pre>
<p>
สุดท้ายเมื่อผู้อ่าน exit จากเนมสเปซ คอนเทนเนอร์จะจบการประมวลผล อิมเมจของคอนเทนเนอร์จะถูกเก็บใน /home/openstack/containers/mybox
<p>
<pre>
root@mybox:/$ 
root@mybox:/$ exit
exit
root@host01:/home/openstack# 
root@host01:/home/openstack# exit
exit
openstack@host01:~$ ls
containers  images
openstack@host01:~$ 
openstack@host01:~$ ls containers/mybox/
MYBOX.txt  bin  dev  etc  home  lib  media  mnt  oldroot  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
openstack@host01:~$ 
openstack@host01:~$
</pre>
<p>
<h2>11. บทสรุป</h2>
<p>
<p>
ในการทดลองนี้ ผู้อ่านได้ลองสร้างอิมเมจของคอนเทนเนอร์ และทดลองใช้เนมสเปซสร้างคอนเทนเนอร์ของเล่นขึ้น สิ่งที่ยังไม่ได้กล่าวถึงในการทดลองคือการกำหนดค่าซีกรุ๊ป (cgroups) อย่างไรก็ตาม วัตถุประสงค์ของการทดลองนี้คือการศึกษาโครงสร้างของคอนเทนเนอร์ ไม่ไช่การสร้างคอนเทนเนอร์ขึ้นเพื่อใช้งาน ผู้เขียนหวังว่าบทความนี้จะเป็นประโยชน์และขอจบการบรรยายเพียงนี้