Connect to server by ssh (`ssh user_name@ip_of_server -p port_of_server_that_ssh_connects`)  
then first update apt package manager by typing following command :  
`sudo apt update && sudo apt upgrade`

then install firewall by typing the following in the terminal :  
`apt install ufw`

now to work with IPV6 check the file in `/etc/default/ufw`. if the file contains <IPV6=yes> then its done.

now be careful next step block **every incoming request for connecting to server** (even you but **after enabling server**).  
write these codes :  
`sudo ufw default deny incoming`  
`sudo ufw default allow outgoing`  
`sudo ufw allow from your_ip_address`  this rule means to listen from IP to all ports but to specify the listen port :  
`sudo ufw allow from your_ip_address to any port listen_port`  
the above line say that to allow connection from that ip.

then type the following code to enable firewall but check the ip that you gave, 3 times :sweat_smile:   
`sudo ufw enable`

then its done setting up the firewall just to have log from ufw we must type : `sudo ufw logging on`  
look for log file in /var/log/ directory (file name : ufw*)

now type the following command and compare it with :  
> Status: active  
Logging: on (low)  
Default: deny (incoming), allow (outgoing), disabled (routed)  
New profiles: skip  
To-----------------------------Action------tFrom    
Anywhere-------------------ALLOW IN----your_ip"

`sudo ufw status verbose`


[link to ufw configuring](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-16-04)

[link to logging part](https://serverfault.com/questions/516838/where-are-the-logs-for-ufw-located-on-ubuntu-server)