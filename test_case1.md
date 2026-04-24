commands:

sudo -i

whoami
w
who
last

hostname
uname -a
uptime

groupadd developers
groupadd qa

cat /etc/group

useradd -m -g developers aman
useradd -m -g developers ritu
useradd -m -g qa karan

id aman
id karan

pkill -u ritu
userdel -r ritu

id ritu


Terminal Log:

himanshu@hsce:/mnt$ sudo -i
[sudo] password for himanshu:
Welcome to Ubuntu 24.04.3 LTS (GNU/Linux 6.6.87.2-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Fri Apr 24 08:18:56 UTC 2026

  System load:  0.0                 Processes:             42
  Usage of /:   1.0% of 1006.85GB   Users logged in:       1
  Memory usage: 10%                 IPv4 address for eth0: 172.28.244.112
  Swap usage:   0%

 * Strictly confined Kubernetes makes edge and IoT secure. Learn how MicroK8s
   just raised the bar for easy, resilient and secure K8s cluster deployment.

   https://ubuntu.com/engage/secure-kubernetes-at-the-edge

This message is shown once a day. To disable it please create the
/root/.hushlogin file.
root@hsce:~# whoami
root
root@hsce:~# w
 08:19:12 up 1 min,  2 users,  load average: 0.00, 0.00, 0.00
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU  WHAT
root     pts/0    -                08:18    0.00s  0.12s  0.06s sudo -i
himanshu pts/1    -                08:17    1:18   0.04s  0.03s -bash
root@hsce:~# who
himanshu pts/1        2026-04-24 08:17
himanshu pts/2        2026-04-24 08:18
root@hsce:~# last
reboot   system boot  6.6.87.2-microso Fri Apr 24 08:17   still running
reboot   system boot  6.6.87.2-microso Tue Apr 21 17:49   still running
reboot   system boot  6.6.87.2-microso Tue Apr 21 09:18   still running
reboot   system boot  6.6.87.2-microso Mon Apr 20 17:03   still running
reboot   system boot  6.6.87.2-microso Sun Apr 19 17:28   still running
reboot   system boot  6.6.87.2-microso Sat Apr 18 09:56   still running
reboot   system boot  6.6.87.2-microso Fri Apr 17 11:22   still running
reboot   system boot  6.6.87.2-microso Fri Apr 17 10:32   still running
reboot   system boot  6.6.87.2-microso Mon Apr 13 12:49   still running
reboot   system boot  6.6.87.2-microso Mon Apr 13 10:56   still running
reboot   system boot  6.6.87.2-microso Mon Apr 13 09:08   still running
reboot   system boot  6.6.87.2-microso Mon Apr 13 09:04   still running
reboot   system boot  6.6.87.2-microso Mon Apr 13 08:19   still running
reboot   system boot  6.6.87.2-microso Mon Apr 13 08:15   still running
reboot   system boot  6.6.87.2-microso Sun Apr 12 17:51   still running
reboot   system boot  6.6.87.2-microso Sun Apr 12 14:53   still running
reboot   system boot  6.6.87.2-microso Sun Apr 12 14:53   still running
reboot   system boot  6.6.87.2-microso Sun Apr 12 14:48   still running
reboot   system boot  6.6.87.2-microso Sun Apr 12 14:34   still running
reboot   system boot  6.6.87.2-microso Sun Apr 12 09:39   still running
reboot   system boot  6.6.87.2-microso Thu Apr  9 18:16   still running
reboot   system boot  6.6.87.2-microso Thu Apr  9 05:58   still running
reboot   system boot  6.6.87.2-microso Thu Apr  9 05:50   still running
reboot   system boot  6.6.87.2-microso Thu Apr  9 05:22   still running
reboot   system boot  6.6.87.2-microso Thu Apr  9 05:19   still running
reboot   system boot  6.6.87.2-microso Thu Apr  9 04:40   still running
reboot   system boot  6.6.87.2-microso Thu Apr  9 04:28   still running
reboot   system boot  6.6.87.2-microso Thu Apr  9 04:27   still running
reboot   system boot  6.6.87.2-microso Thu Apr  9 04:26   still running
reboot   system boot  6.6.87.2-microso Thu Apr  9 04:24   still running
reboot   system boot  6.6.87.2-microso Wed Apr  8 19:34   still running
reboot   system boot  6.6.87.2-microso Wed Apr  8 08:13   still running
reboot   system boot  6.6.87.2-microso Wed Apr  8 04:52   still running
reboot   system boot  6.6.87.2-microso Sun Apr  5 16:32   still running
reboot   system boot  6.6.87.2-microso Fri Apr  3 04:10   still running
reboot   system boot  6.6.87.2-microso Thu Apr  2 09:19   still running
reboot   system boot  6.6.87.2-microso Wed Apr  1 09:16   still running
reboot   system boot  6.6.87.2-microso Tue Mar 31 08:32   still running
reboot   system boot  6.6.87.2-microso Tue Mar 31 08:05   still running
reboot   system boot  6.6.87.2-microso Tue Mar 31 05:34   still running
reboot   system boot  6.6.87.2-microso Mon Mar 30 17:14   still running
reboot   system boot  6.6.87.2-microso Mon Mar 30 14:20   still running
reboot   system boot  6.6.87.2-microso Fri Mar 27 09:43   still running
reboot   system boot  6.6.87.2-microso Fri Mar 27 05:20   still running
reboot   system boot  6.6.87.2-microso Wed Mar 25 11:53   still running
reboot   system boot  6.6.87.2-microso Wed Mar 25 11:37   still running
reboot   system boot  6.6.87.2-microso Wed Mar 25 04:25   still running
reboot   system boot  6.6.87.2-microso Wed Mar 25 04:11   still running
reboot   system boot  6.6.87.2-microso Mon Mar 23 13:50   still running
reboot   system boot  6.6.87.2-microso Sat Mar 21 14:08   still running
reboot   system boot  6.6.87.2-microso Thu Mar 19 13:28   still running
reboot   system boot  6.6.87.2-microso Thu Mar 19 13:27   still running
reboot   system boot  6.6.87.2-microso Thu Mar 19 13:19   still running
reboot   system boot  6.6.87.2-microso Thu Mar 19 13:16   still running
reboot   system boot  6.6.87.2-microso Wed Mar 18 13:42   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 13:45   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 13:45   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 13:44   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 13:43   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 13:03   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 13:02   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 13:01   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 12:55   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 12:53   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 12:52   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 08:37   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 08:36   still running
reboot   system boot  6.6.87.2-microso Tue Mar 17 08:29   still running
reboot   system boot  6.6.87.2-microso Sun Mar 15 09:55   still running
reboot   system boot  6.6.87.2-microso Sun Mar 15 09:55   still running
reboot   system boot  6.6.87.2-microso Sun Mar 15 09:54   still running
reboot   system boot  6.6.87.2-microso Sun Mar 15 09:54   still running
reboot   system boot  6.6.87.2-microso Sun Mar 15 09:53   still running
reboot   system boot  6.6.87.2-microso Mon Jan  5 14:38   still running
reboot   system boot  6.6.87.2-microso Mon Jan  5 13:46   still running
reboot   system boot  6.6.87.2-microso Mon Jan  5 12:35   still running
reboot   system boot  6.6.87.2-microso Thu Jan  1 05:12   still running
reboot   system boot  6.6.87.2-microso Fri Dec 19 14:50   still running
reboot   system boot  6.6.87.2-microso Tue Dec 16 12:30   still running
reboot   system boot  6.6.87.2-microso Thu Nov 27 17:48   still running
reboot   system boot  6.6.87.2-microso Wed Nov 26 16:58   still running
reboot   system boot  6.6.87.2-microso Fri Nov  7 04:00   still running
reboot   system boot  6.6.87.2-microso Thu Nov  6 04:02   still running
reboot   system boot  6.6.87.2-microso Wed Nov  5 12:40   still running
reboot   system boot  6.6.87.2-microso Wed Nov  5 10:20   still running
reboot   system boot  6.6.87.2-microso Mon Nov  3 05:33   still running
reboot   system boot  6.6.87.2-microso Sun Nov  2 18:30   still running
reboot   system boot  6.6.87.2-microso Fri Oct 31 14:39   still running
reboot   system boot  6.6.87.2-microso Mon Oct 27 16:36   still running
reboot   system boot  6.6.87.2-microso Sun Oct 19 05:38   still running
reboot   system boot  6.6.87.2-microso Sat Oct 18 02:26   still running
reboot   system boot  6.6.87.2-microso Fri Oct 17 13:16   still running
reboot   system boot  6.6.87.2-microso Fri Oct 17 09:53   still running
reboot   system boot  6.6.87.2-microso Wed Oct 15 16:59   still running
reboot   system boot  6.6.87.2-microso Mon Oct  6 13:19   still running
reboot   system boot  6.6.87.2-microso Mon Oct  6 13:15   still running
reboot   system boot  6.6.87.2-microso Mon Sep 22 16:55   still running
reboot   system boot  6.6.87.2-microso Sat Sep 20 16:50   still running
reboot   system boot  6.6.87.2-microso Fri Sep 19 05:18   still running
reboot   system boot  6.6.87.2-microso Tue Sep 16 17:40   still running
reboot   system boot  6.6.87.2-microso Thu Sep 11 14:40   still running
reboot   system boot  6.6.87.2-microso Thu Sep 11 10:49   still running
reboot   system boot  6.6.87.2-microso Wed Sep 10 13:11   still running
reboot   system boot  6.6.87.2-microso Sat Sep  6 13:50   still running
reboot   system boot  6.6.87.2-microso Sat Sep  6 05:26   still running
reboot   system boot  6.6.87.2-microso Fri Sep  5 14:50   still running
reboot   system boot  6.6.87.2-microso Fri Sep  5 14:40   still running
reboot   system boot  6.6.87.2-microso Thu Aug 28 13:07   still running
reboot   system boot  6.6.87.2-microso Thu Aug 28 08:39   still running
reboot   system boot  6.6.87.2-microso Thu Aug 28 05:23   still running
reboot   system boot  6.6.87.2-microso Wed Aug 27 18:12   still running
reboot   system boot  6.6.87.2-microso Wed Aug 27 16:39   still running
reboot   system boot  6.6.87.2-microso Wed Aug 27 16:31   still running
reboot   system boot  6.6.87.2-microso Wed Aug 27 16:18   still running
reboot   system boot  6.6.87.2-microso Wed Aug 27 16:03   still running
reboot   system boot  6.6.87.2-microso Wed Aug 27 16:00   still running
reboot   system boot  6.6.87.2-microso Wed Aug 27 15:57   still running
reboot   system boot  6.6.87.2-microso Wed Aug 27 15:53   still running
reboot   system boot  6.6.87.2-microso Wed Aug 27 09:24   still running
reboot   system boot  6.6.87.2-microso Tue Aug 26 14:49   still running
reboot   system boot  6.6.87.2-microso Tue Aug 26 14:47   still running
reboot   system boot  6.6.87.2-microso Tue Aug 26 14:43   still running
reboot   system boot  6.6.87.2-microso Tue Aug 26 14:41   still running
reboot   system boot  6.6.87.2-microso Tue Aug 26 14:39   still running
reboot   system boot  6.6.87.2-microso Tue Aug 26 14:36   still running
reboot   system boot  6.6.87.2-microso Tue Aug 26 14:34   still running
reboot   system boot  6.6.87.2-microso Tue Aug 26 14:29   still running
reboot   system boot  6.6.87.2-microso Tue Aug 26 14:06   still running
reboot   system boot  6.6.87.2-microso Tue Aug 26 13:38   still running
reboot   system boot  6.6.87.2-microso Mon Aug 25 13:38   still running
reboot   system boot  6.6.87.2-microso Sat Aug 23 14:10   still running
reboot   system boot  6.6.87.2-microso Sat Aug 23 09:41   still running
reboot   system boot  6.6.87.2-microso Fri Aug 22 17:04   still running
reboot   system boot  6.6.87.2-microso Fri Aug 22 10:18   still running
reboot   system boot  6.6.87.2-microso Thu Aug 21 10:42   still running
reboot   system boot  6.6.87.2-microso Wed Aug 20 17:03   still running
reboot   system boot  6.6.87.2-microso Wed Aug 20 14:44   still running
reboot   system boot  6.6.87.2-microso Wed Aug 20 14:37   still running
reboot   system boot  6.6.87.2-microso Mon Aug 18 18:18   still running
reboot   system boot  6.6.87.2-microso Mon Aug 18 14:30   still running
reboot   system boot  6.6.87.2-microso Mon Aug 18 13:31   still running
reboot   system boot  6.6.87.2-microso Mon Aug 18 07:10   still running
reboot   system boot  6.6.87.2-microso Mon Aug 18 07:09   still running
reboot   system boot  6.6.87.2-microso Mon Aug 18 07:08   still running
reboot   system boot  6.6.87.2-microso Mon Aug 18 06:58   still running
reboot   system boot  6.6.87.2-microso Mon Aug 18 06:57   still running
reboot   system boot  6.6.87.2-microso Mon Aug 18 06:51   still running
reboot   system boot  6.6.87.2-microso Mon Aug 18 06:36   still running
reboot   system boot  6.6.87.2-microso Sat Aug 16 14:36   still running
reboot   system boot  6.6.87.2-microso Sat Aug 16 13:22   still running
reboot   system boot  6.6.87.2-microso Wed Aug 13 17:03   still running
reboot   system boot  6.6.87.2-microso Wed Aug 13 13:21   still running
reboot   system boot  6.6.87.2-microso Wed Aug 13 13:20   still running
reboot   system boot  6.6.87.2-microso Wed Aug 13 13:18   still running

wtmp begins Wed Aug 13 13:18:44 2025
root@hsce:~# hostname
hsce
root@hsce:~# uname -a
Linux hsce 6.6.87.2-microsoft-standard-WSL2 #1 SMP PREEMPT_DYNAMIC Thu Jun  5 18:30:46 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux
root@hsce:~# uptime
 08:19:34 up 1 min,  2 users,  load average: 0.00, 0.00, 0.00
root@hsce:~# groupadd developers
groupadd qa
root@hsce:~# cat /etc/group
root:x:0:
daemon:x:1:
bin:x:2:
sys:x:3:
adm:x:4:syslog,himanshu
tty:x:5:
disk:x:6:
lp:x:7:
mail:x:8:
news:x:9:
uucp:x:10:
man:x:12:
proxy:x:13:
kmem:x:15:
dialout:x:20:
fax:x:21:
voice:x:22:
cdrom:x:24:himanshu
floppy:x:25:
tape:x:26:
sudo:x:27:himanshu
audio:x:29:
dip:x:30:himanshu
www-data:x:33:
backup:x:34:
operator:x:37:
list:x:38:
irc:x:39:
src:x:40:
shadow:x:42:
utmp:x:43:
video:x:44:
sasl:x:45:
plugdev:x:46:himanshu
staff:x:50:
games:x:60:
users:x:100:himanshu
nogroup:x:65534:
systemd-journal:x:999:
systemd-network:x:998:
crontab:x:997:
systemd-timesync:x:996:
input:x:995:
sgx:x:994:
kvm:x:993:
render:x:992:
messagebus:x:101:
syslog:x:102:
systemd-resolve:x:991:
uuidd:x:103:
_ssh:x:104:
landscape:x:105:
polkitd:x:990:
admin:x:106:
netdev:x:107:
himanshu:x:1000:
ssl-cert:x:108:postgres
postgres:x:109:
redis:x:110:
docker:x:111:himanshu
developers:x:1001:
qa:x:1002:
root@hsce:~# useradd -m -g developers aman
useradd -m -g developers ritu
useradd -m -g qa karan
root@hsce:~# id aman
id karan
uid=1001(aman) gid=1001(developers) groups=1001(developers)
uid=1003(karan) gid=1002(qa) groups=1002(qa)
root@hsce:~# pkill -u ritu
root@hsce:~# userdel -r ritu
userdel: ritu mail spool (/var/mail/ritu) not found
root@hsce:~# id ritu
id: ‘ritu’: no such user
root@hsce:~#