first check that your zookeepers are ok (means zookeepers are run and not in standalone mode if you have more than one zookeeper)   
you can do that by running zkServer in the bin folder of zookeeper by this command : `zkServer.sh status`

download and copy kafka to servers (recommend kafka_2.12-2.3.0 version (for zookeeper recommend version is zookeeper-3.4.14))  
extract the kafka file `tar -xzf kafka_2.12-2.3.0.tgz`  
to here we follow [doc](http://kafka.apache.org/documentation.html#quickstart)

for each server we must run the `kafka-2.12-2.3.0/bin/kafka-server-start.sh kafka-2.12-2.3.0/config/server.properties`  
**but** first change the properties file as follow :  
* change the broker id to make it unique for each server
* add these lines :  
`listeners=PLAINTEXT://0.0.0.0:9092`  
`advertised.listeners=PLAINTEXT://ip_of_the_server_that_you_are_in:9092`  
9092 is the port kafka will be listen on  
* change log directory (not very important but do it) `log.dirs=/home/jimbo/kafka_log_dir`  
* change this lines value as you want (3 is nice) : `offsets.topic.replication.factor=1`  
* change the value of `zoookeeper.connect` to `zookeeper.connect=144.76.24.115:2181,144.76.119.111:2181,5.9.110.169:2181` that in it evry ip is ip of the server that zookeeper in run on and port that zookeeper is run

now kafka setup is done. start the kafka (you can add `-daemon` flag to start kafka in background)
