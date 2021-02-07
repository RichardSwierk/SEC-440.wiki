## vyos1 configure
`richard.swierk@vyos1-richard:~$ config`                            
`richard.swierk@vyos1-richard# set system host-name vyos1-richard`                         
`richard.swierk@vyos1-richard# set interfaces ethernet eth0 description 'WAN'`                        
`richard.swierk@vyos1-richard# set interfaces ethernet eth0 address 10.0.17.28/24`                           
`richard.swierk@vyos1-richard# set interfaces ethernet eth1 description 'LAN'`                   
`richard.swierk@vyos1-richard# set interfaces ethernet eth1 address 10.0.5.2/24`                      
`richard.swierk@vyos1-richard# set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
`richard.swierk@vyos1-richard# set high-availability vrrp group wangroup18 vrid 168`                                 
`richard.swierk@vyos1-richard# set high-availability vrrp group wangroup18 interface eth0`                                
`richard.swierk@vyos1-richard# set high-availability vrrp group wangroup18 virtual-address 10.0.17.88/24`                           
`richard.swierk@vyos1-richard# set high-availability vrrp group langroup18 vrid 10`                              
`richard.swierk@vyos1-richard# set high-availability vrrp group langroup18 interface eth1`                                  
`richard.swierk@vyos1-richard# set high-availability vrrp group langroup18 virtual-address 10.0.5.1/24`                        
           
`richard.swierk@vyos1-richard# commit`                    
`richard.swierk@vyos1-richard# save`       

## vyos2 Configure
`richard.swierk@vyos2-richard:~$ config`                            
`richard.swierk@vyos2-richard# set system host-name vyos1-richard`                         
`richard.swierk@vyos2-richard# set interfaces ethernet eth0 description 'WAN'`                        
`richard.swierk@vyos2-richard# set interfaces ethernet eth0 address 10.0.17.68/24`                           
`richard.swierk@vyos2-richard# set interfaces ethernet eth1 description 'LAN'`                   
`richard.swierk@vyos2-richard# set interfaces ethernet eth1 address 10.0.5.3/24`                      
`richard.swierk@vyos2-richard# set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
`richard.swierk@vyos2-richard# set high-availability vrrp group wangroup18 vrid 168`                                 
`richard.swierk@vyos2-richard# set high-availability vrrp group wangroup18 interface eth0`                                
`richard.swierk@vyos2-richard# set high-availability vrrp group wangroup18 virtual-address 10.0.17.88/24`                           
`richard.swierk@vyos2-richard# set high-availability vrrp group langroup18 vrid 10`                              
`richard.swierk@vyos2-richard# set high-availability vrrp group langroup18 interface eth1`                                  
`richard.swierk@vyos2-richard# set high-availability vrrp group langroup18 virtual-address 10.0.5.1/24`                        
                     
`richard.swierk@vyos2-richard# commit`                    
`richard.swierk@vyos2-richard# save`                        
                          
## web01 Configure                                 
  
`richard.swierk@web01-richard:~$ sudo nmtui`                                   
ip=10.0.5.100                                          
gateway=10.0.5.1                           
`richard.swierk@web01-richard:~$ sudo yum install httpd`                         
`richard.swierk@web01-richard:~$ sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`                           
`richard.swierk@web01-richard:~$ sudo yum install google-authenticator`                        
`richard.swierk@web01-richard:~$ google-authenticator`                             
`richard.swierk@web01-richard:~$ sudo echo "auth required pam_google_authenticator.so nullok" >> /etc/pam.d/sshd`                        
`richard.swierk@web01-richard:~$ sudo nano /etc/ssh/sshd_config`                         
. . .                                                
# Change to no to disable s/key passwords                    
ChallengeResponseAuthentication yes                  
#ChallengeResponseAuthentication no                               
. . .                                   


