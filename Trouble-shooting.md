### PHP
#### composer memory issues
 - change /etc/php.ini file

       memory_limit=4096M
 - Make sure enough free swap space is available (sudo)
      
       /bin/dd if=/dev/zero of=/var/swap.1 bs=1M count=1024
       /sbin/mkswap /var/swap.1
       /sbin/swapon /var/swap.1

#### File upload issues
 - change /etc/php.ini file

        upload_max_filesize = 50M
        post_max_size = 50M

### Mysql
##### The server quit without updating PID file (/usr/local/mysql/data/davidm_macbook_pro.pid)
 - remove all .err files in /usr/local/var/mysql
 - create file davidm_macbook_pro.pid in /usr/local/var/mysql
        
        touch davidm_macbook_pro.pid
 - execute

        /usr/local/mysql/support-files/mysql.server restart  

    **Do not start server with sudo!**

### Apache
##### 'ErrorException' with message 'file_put_contents(...app/storage/sessions/e8fe...): failed to open stream: Permission denied' in ...bootstrap/compiled.php...
 - go to the *app* directory of laravel and execute:

          chmod -R 757 storage

##### After server restart 'Symbolic link not allowed or link target not accessible:'

          getenforce

If Enforcing

          setenforce 0