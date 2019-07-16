first download the installation folder and copy it to server by this command :  
`scp -P <port of server that listen> <file> <username>@<IP address or hostname>:<Destination>`  
for example " scp -P 22 jdk.tar.gz jimbo@8.8.8.8:~/ "  
then unzip it by unzip command : `unzip jdk_name`  
add these two lines to .bashrc file and its done :  
`JAVA_HOME=/home/jimbo/jdk  
export PATH=$JAVA_HOME/bin:$PATH`  