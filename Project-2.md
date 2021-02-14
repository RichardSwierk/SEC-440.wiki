## web02 setup

`[root@localhost ~]# useradd richard.swierk`                                
`[root@localhost ~]# passwd richard.swierk`                           
`[root@localhost ~]# usermod -G wheel richard.swierk`    
`richard.swierk@web02-richard:~$ sudo nmtui`                                   
ip=10.0.5.101                                          
gateway=10.0.5.1                                    
`richard.swierk@web02-richard:~$ sudo echo "PermitRootLogin no" >> /etc/ssh/sshd_config`                  
`richard.swierk@web02-richard:~$ sudo firewall-cmd --permanent --add-servoce=ssh`                 
`richard.swierk@web02-richard:~$ sudo firewall-cmd --permanent --add-service=http`                    
`richard.swierk@web02-richard:~$ sudo firewall-cmd --reload`                                          
`richard.swierk@web02-richard:~$ sudo echo "<html><body><h1>Web02-Richard</h1></body></html>" >> /var/www/html/index.html`                                      
`richard.swierk@web02-richard:~$ sudo systemctl httpd start`                                      
`richard.swierk@web02-richard:~$ sudo systemctl sshd start`                                 

## vyos01 setup

`richard.swierk@vyos1-richard# set nat destination rule 30 destination port 22,80`                                       
`richard.swierk@vyos1-richard# set nat destination rule 30 inbound-interface eth0`                       
`richard.swierk@vyos1-richard# set nat destination rule 30 protocol tcp`                                
`richard.swierk@vyos1-richard# set nat destination rule 30 translation address 10.0.5.101`    
`richard.swierk@vyos1-richard# commit`                    
`richard.swierk@vyos1-richard# save`                                    

## vyos02 setup


`richard.swierk@vyos2-richard# set nat destination rule 30 destination port 22,80`                                       
`richard.swierk@vyos2-richard# set nat destination rule 30 inbound-interface eth0`                       
`richard.swierk@vyos2-richard# set nat destination rule 30 protocol tcp`                                
`richard.swierk@vyos2-richard# set nat destination rule 30 translation address 10.0.5.101`    
`richard.swierk@vyos2-richard# commit`                    
`richard.swierk@vyos2-richard# save`                                    
