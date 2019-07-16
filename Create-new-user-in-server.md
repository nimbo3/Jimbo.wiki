1. Connect to server with root user.
2. execute this command:  
`adduser jimbo`  
3. now add this user to sudo group by the following command :  
`usermod -aG sudo username`

for checking the operation execute these commands :  
this command will change the user to jimbo : `su - jimbo`  
now execute this. you should see 'root' as output : `sudo whoami`

[link](https://linuxize.com/post/how-to-create-a-sudo-user-on-ubuntu/)