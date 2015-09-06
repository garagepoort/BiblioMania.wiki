##### ERROR! The server quit without updating PID file (/usr/local/mysql/data/davidm_macbook_pro.pid)
try:
 - remove all .err files in /usr/local/var/mysql
 - create file davidm_macbook_pro.pid in /usr/local/var/mysql -> **touch davidm_macbook_pro.pid**
 - /usr/local/mysql/support-files/mysql.server restart  

    **Do not start server with sudo!**