## vyos1 configure
`richard.swierk@vyos1-richard:~$ config`                            
`richard.swierk@vyos1-richard# set system host-name vyos1-richard`                         
`richard.swierk@vyos1-richard# set interfaces ethernet eth0 description 'WAN'`                        
`richard.swierk@vyos1-richard# set interfaces ethernet eth0 address 10.0.17.28/24`                           
`richard.swierk@vyos1-richard# set interfaces ethernet eth1 description 'LAN'`                   
`richard.swierk@vyos1-richard# set interfaces ethernet eth1 address 10.0.5.2/24`                      
`richard.swierk@vyos1-richard# set high-availability vrrp group wangroup18 vrid 168`                                 
`richard.swierk@vyos1-richard# set high-availability vrrp group wangroup18 interface eth0`                                
`richard.swierk@vyos1-richard# set high-availability vrrp group wangroup18 virtual-address 10.0.17.88/24`                           
`richard.swierk@vyos1-richard# set high-availability vrrp group langroup18 vrid 10`                              
`richard.swierk@vyos1-richard# set high-availability vrrp group langroup18 interface eth1`                                  
`richard.swierk@vyos1-richard# set high-availability vrrp group langroup18 virtual-address 10.0.5.1/24`                        
`richard.swierk@vyos1-richard# set nat destination rule 100 description "http to web01 on LAN"`                         
`richard.swierk@vyos1-richard# set nat destination rule 100 destination address 10.0.5.0/24`                     
`richard.swierk@vyos1-richard# set nat destination rule 100 destination port 80`                            
`richard.swierk@vyos1-richard# set nat destination rule 100 inbound-interface eth1`                       
`richard.swierk@vyos1-richard# set nat destination rule 100 protocol tcp`                             
`richard.swierk@vyos1-richard# set nat destination rule 100 translation address 10.0.5.100`                      
`richard.swierk@vyos1-richard# set nat destination rule 100 translation port 80`                         
`richard.swierk@vyos1-richard# set nat destination rule 200 description "ssh to web01 on LAN"`                        
`richard.swierk@vyos1-richard# set nat destination rule 200 destination address 10.0.5.0/24`                        
`richard.swierk@vyos1-richard# set nat destination rule 200 destination port 22`                          
`richard.swierk@vyos1-richard# set nat destination rule 200 inbound-interface eth1`                          
`richard.swierk@vyos1-richard# set nat destination rule 200 protocol tcp`                          
`richard.swierk@vyos1-richard# set nat destination rule 200 translation address 10.0.5.100`                         
`richard.swierk@vyos1-richard# set nat destination rule 200 translation port 22`                          
`richard.swierk@vyos1-richard# commit`                    
`richard.swierk@vyos1-richard# save`       

## vyos2 Configure
`richard.swierk@vyos2-richard:~$ config`                            
`richard.swierk@vyos2-richard# set system host-name vyos1-richard`                         
`richard.swierk@vyos2-richard# set interfaces ethernet eth0 description 'WAN'`                        
`richard.swierk@vyos2-richard# set interfaces ethernet eth0 address 10.0.17.68/24`                           
`richard.swierk@vyos2-richard# set interfaces ethernet eth1 description 'LAN'`                   
`richard.swierk@vyos2-richard# set interfaces ethernet eth1 address 10.0.5.3/24`                      
`richard.swierk@vyos2-richard# set high-availability vrrp group wangroup18 vrid 168`                                 
`richard.swierk@vyos2-richard# set high-availability vrrp group wangroup18 interface eth0`                                
`richard.swierk@vyos2-richard# set high-availability vrrp group wangroup18 virtual-address 10.0.17.88/24`                           
`richard.swierk@vyos2-richard# set high-availability vrrp group langroup18 vrid 10`                              
`richard.swierk@vyos2-richard# set high-availability vrrp group langroup18 interface eth1`                                  
`richard.swierk@vyos2-richard# set high-availability vrrp group langroup18 virtual-address 10.0.5.1/24`                        
`richard.swierk@vyos2-richard# set nat destination rule 100 description "http to web01 on LAN"`                         
`richard.swierk@vyos2-richard# set nat destination rule 100 destination address 10.0.5.0/24`                     
`richard.swierk@vyos2-richard# set nat destination rule 100 destination port 80`                            
`richard.swierk@vyos2-richard# set nat destination rule 100 inbound-interface eth1`                       
`richard.swierk@vyos2-richard# set nat destination rule 100 protocol tcp`                             
`richard.swierk@vyos2-richard# set nat destination rule 100 translation address 10.0.5.100`                      
`richard.swierk@vyos2-richard# set nat destination rule 100 translation port 80`                         
`richard.swierk@vyos2-richard# set nat destination rule 200 description "ssh to web01 on LAN"`                        
`richard.swierk@vyos2-richard# set nat destination rule 200 destination address 10.0.5.0/24`                        
`richard.swierk@vyos2-richard# set nat destination rule 200 destination port 22`                          
`richard.swierk@vyos2-richard# set nat destination rule 200 inbound-interface eth1`                          
`richard.swierk@vyos2-richard# set nat destination rule 200 protocol tcp`                          
`richard.swierk@vyos2-richard# set nat destination rule 200 translation address 10.0.5.100`                         
`richard.swierk@vyos2-richard# set nat destination rule 200 translation port 22`                          
`richard.swierk@vyos2-richard# commit`                    
`richard.swierk@vyos2-richard# save`    