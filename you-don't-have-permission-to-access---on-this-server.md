I found there some solutions to resolve this issue.
1. modify the /etc/http/conf/httpd.conf
find the Directory element, change the "Deny
`
<Directory "项目路径">
        Options Indexes FollowSymLinks +Includes
        AllowOverride None
        Order allow,deny
        Deny from all  ->  **Allow from all**
</Directory>
`
2. change the owner of your website directory.
 Example:
     chown apache:apache /home/app/xjjf
3. make sure the SELinux is disabled.