for each server create a directory for zookeeper data and in that create a file by name *myid* and in that echo the number of server(the number is important to match the future configs)  
example file -> path : /home/jimbo/zookeeper/myid (myid file dont have extension and contains only a number)

now open the zookeeper configs, `zoo.cfg` in `conf` folder of zookeeper (`/home/jimbo/zookeeper-3.4.14/conf/zoo.cfg`)  
this config should be like this :  
`dataDir=/home/jimbo/zookeeper`  
`clientPort=2181`  
`maxClientCnxns=200`  
`tickTime=2000`  
`server.1=144.76.119.111:2888:3888`  
`server.2=144.76.24.115:2888:3888`  
`server.3=5.9.110.169:2888:3888`  
`initLimit=20`  
`syncLimit=10`  
in lines of `servers.NUM` the number is important to be the number that we already have created in myid file and zookeeper will found it by checking the `dataDir`.  
`clientport` is the port that zookeeper will run on.  
change the IPs due to your servers IP.  
leave the rest unchanged (dont change `:2888:3888` at the end of IPs)

configs are done we just need to run zookeeper on server.  
it is highly recommend to use odd number of zookeeper (failure might happen in even)  

for running zookeeper go to bin folder of zookeeper and run `./zkServer.sh start`  
do this for all servers and after that check the zookeeper by this command : `./zkServer.sh status`  
now you must have a leader zookeeper and some follower zookeeper.

two reason why above instructions might not work:  
* a zookeeper (except this) is running already like hbase zookeeper or kafkas zookeeper. in this case your zookeeper will say i am in standalone mode  
* bad version of zookeeper is used (you download source codes, thats wrong) use version 3.4.14. in this case zookeeper wont start (`FAILED TO START`)