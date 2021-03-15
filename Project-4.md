## U1 config                     
`sudo adduser richard.swierk --force-badname`                          
`sudo usermod -aG sudo richard.swierk`                                    
`sudo nano /etc/netplan/99_config.yaml`                          

`sudo netplan apply`                            
`sudo apt-get update`                        
`sudo apt-get install apache2 mysql-server php php-mysql libapache2-mod-php php-xml php-mbstring keepalived --yes`                                  
`sudo nano /etc/keepalived/keepalived.conf`                                    
vrrp_instance VI_1 {                                  
    state MASTER                         
    interface ens160                      
    virtual_router_id 71                     
    priority 255                   
    advert_int 1                      
    authentication {                      
        auth_type PASS                    
        auth_pass Ch@mpl@1n!21                      
    }                     
    virtual_ipaddress {                    
        10.0.6.5/24                                     
    }                     
}  
