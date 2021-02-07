## vyos1
`config`                            
`set system host-name vyos1-richard`                         
`set interfaces ethernet eth0 description 'WAN'`                        
`set interfaces ethernet eth0 address 10.0.17.28/24`                           
`set interfaces ethernet eth1 description 'LAN'`                   
`set interfaces ethernet eth1 address 10.0.5.2/24`                      
`set high-availability vrrp group wangroup18 vrid 168`                                 
`set high-availability vrrp group wangroup18 interface eth0`                                
`set high-availability vrrp group wangroup18 virtual-address 10.0.17.88/24`                           
`set high-availability vrrp group langroup18 vrid 10`                              
`set high-availability vrrp group langroup18 interface eth1`                                  
`set high-availability vrrp group langroup18 virtual-address 10.0.5.1/24`                        
`set nat destination rule 100 description "http to web01 on LAN"`                         
`set nat destination rule 100 destination address 10.0.5.0/24`                     
`set nat destination rule 100 destination port 80`                            
`set nat destination rule 100 inbound-interface eth1`                       
`set nat destination rule 100 protocol tcp`                             
`set nat destination rule 100 translation address 10.0.5.100`                      
`set nat destination rule 100 translation port 80`                         
`set nat destination rule 200 description "ssh to web01 on LAN"`                        
`set nat destination rule 200 destination address 10.0.5.0/24`                        
`set nat destination rule 200 destination port 22`                          
`set nat destination rule 200 inbound-interface eth1`                          
`set nat destination rule 200 protocol tcp`                          
`set nat destination rule 200 translation address 10.0.5.100`                         
`set nat destination rule 200 translation port 22`                          
`commit`                    
`save`               