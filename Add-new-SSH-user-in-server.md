1. Connect to server with root user.
2. execute this command:  
`adduser jimbo`  
3. now add this user to sudo group by the following command :  
`usermod -aG sudo jimbo`

for checking the operation execute these commands :  
this command will change the user to jimbo : `su - jimbo`  
now execute this. you should see 'root' as output : `sudo whoami`

[link](https://linuxize.com/post/how-to-create-a-sudo-user-on-ubuntu/)

4. [Access SSH connect to new user](https://askubuntu.com/questions/16650/create-a-new-ssh-user-on-ubuntu-server):  
   edit /etc/ssh/sshd_config with this command: `vim /etc/ssh/sshd_config`  
   add following lines at the end of file:   
    `Port 3031`   
    `PermitRootLogin no`   
    `AllowUsers jimbo`   

5. execute this command to restart sshd service:   
    `sudo service sshd restart`