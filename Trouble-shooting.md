### Mysql
##### The server quit without updating PID file (/usr/local/mysql/data/davidm_macbook_pro.pid)
 - remove all .err files in /usr/local/var/mysql
 - create file davidm_macbook_pro.pid in /usr/local/var/mysql -> **touch davidm_macbook_pro.pid**
 - /usr/local/mysql/support-files/mysql.server restart  

    **Do not start server with sudo!**

### Apache
##### mac.ERROR: exception 'ErrorException' with message 'file_put_contents(/Users/davidmaes/Development/personal/BiblioMania/app/storage/sessions/e8fed9a840c9dc178dac8fdf9b9a9a083e8446b7): failed to open stream: Permission denied' in /Users/davidmaes/Development/personal/BiblioMania/bootstrap/compiled.php:4221
 - go to the *app* directory of laravel and execute:

          chmod -R 757 storage