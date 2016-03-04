# you don't have permission to access   on this server

标签（空格分隔）： 未分类

---

When we use the apache as the web servers, we often encounter the forbidden issu like this article title, it is very boring and waste our time to resolve them.
I did some reserch online and collect some solutions to resolve this issue. I hope it can help you guys save time and earn money easily.

### 1 modify the /etc/http/conf/httpd.conf
find the Directory element, change the "Deny from all" to "Allow from all"
```xml
<Directory "项目路径">
        Options Indexes FollowSymLinks +Includes
        AllowOverride None
        Order allow,deny
        Deny from all  ->  Allow from all
</Directory>
```
### 2 change the owner of your website directory.
if you app's user is apache, you need to change your app directory owner to apache.
Example:
```shell
     chown apache:apache /home/app/xjjf
```
### 3 make sure the SELinux is disabled.
This issue struggles me many days, becuase i tried all above solutions, but the problem is still there, it is so suck, i am frustrated so much.
see the SELinux status:
```shell
/usr/sbin/sestatus -v  
```
or
```shell
getenforce                 
```
disable the SELinux temporary
```shell
setenforce 0 
```
disable the SELinux permanently
```shell
vi /etc/selinux/config 
change SELINUX=enforcing to SELINUX=disabled
reboot your host
```

