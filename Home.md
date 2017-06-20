Welcome to the filebeats wiki!

#SERVICES  
systemctl restart filebeat  
systemctl status filebeat  

#LISTENING PORTS  
lsof -i :5044  

#LOGS  
tail -f /var/log/filebeat/filebeat

#Test config  
/usr/share/filebeat/bin/filebeat.sh -filebeat -e -d "*"  

#INSTALL  
#Install File Beats on Linux  
#https://www.elastic.co/guide/en/beats/filebeat/current/filebeat-installation.html  
 
#Decide what logs do you want in Linux?  
#https://www.elastic.co/guide/en/beats/filebeat/current/filebeat-configuration.html  
#SecOps requires:  
#/var/log/messages  
#/var/log/auth.log  
#/var/log/secure  
#/var/log/boot.log  
#/var/log/dmesg  
#/var/log/kern.log  
#/var/log/faillog  
#/var/log/cron  
#/var/log/yum.log  
#/var/log/maillog or /var/log/mail.log  
#var/log/httpd/ or web server log  
#var/log/mysqld.log or /var/log/mysql.log  
#**BEST/**var/log/*.log  

#Request Certificate Download from SecOps (in our Google Drive) for the cert below  
#Beats config to communicate with Logstash below:  
 
#SSL Termination on AWS ELB 
#SSL on port 5044 via FQDN 546533380337-usev-prod-secops-log.medallia.com or lt.medallia.com  