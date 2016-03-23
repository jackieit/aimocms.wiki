指定nginx 为其它目录时需要设置Selinux

chcon -Rt httpd_sys_content_t /path/to/www 
chcon -R -t httpd_log_t  /srv/www/etcspl/logs/ 

mysql_data_dir

chcon -Rt mysqld_db_t /home/data/mysql 