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
                                
`set interfaces ethernet eth2 description 'OPT'`                             
`set interfaces ethernet eth2 address 10.0.6.2/24`                             
`set high-availability vrrp group optgroup18 vrid 20`                                         
`set high-availability vrrp group optgroup18 interface eth2`                                             
`set high-availability vrrp group optgroup18 virtual-address 10.0.6.1/24`                                

## vyos02 setup

`set interfaces ethernet eth2 description 'OPT'`                             
`set interfaces ethernet eth2 address 10.0.6.3/24`                             
`set high-availability vrrp group optgroup18 vrid 20`                                         
`set high-availability vrrp group optgroup18 interface eth2`                                             
`set high-availability vrrp group optgroup18 virtual-address 10.0.6.1/24`                                
                               
## ha1 setup

`sudo nano /etc/netplan/99_config.yaml`                  
`sudo netplan apply`                                