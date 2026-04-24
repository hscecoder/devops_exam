commands:

cd ~
touch index.html
nano index.html
ls -l index.html
chmod 777 index.html
ls -l index.html
chown www-data:www-data index.html
ls -l index.html
chmod 755 index.html
ls -l index.html

Terminial log:

root@hsce:~# cd ~
root@hsce:~# pwd
/root
root@hsce:~# touch index.html
root@hsce:~# ls
index.html
root@hsce:~# nano index.html
root@hsce:~# ls -l index.html
-rw-r--r-- 1 root root 59 Apr 24 08:26 index.html
root@hsce:~# chmod 777 index.html
root@hsce:~# ls -l index.html
-rwxrwxrwx 1 root root 59 Apr 24 08:26 index.html
root@hsce:~# sudo chown www-data:www-data index.html
root@hsce:~# ls -l index.html
-rwxrwxrwx 1 www-data www-data 59 Apr 24 08:26 index.html
root@hsce:~# chmod 755 index.html
root@hsce:~# ls -l index.html
-rwxr-xr-x 1 www-data www-data 59 Apr 24 08:26 index.html
root@hsce:~#
