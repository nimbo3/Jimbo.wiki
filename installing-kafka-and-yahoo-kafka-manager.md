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



now we set up yahoo kafka manager for metric and working with kafka better and easier.  
for each server (that have kafka installed) add this line of code `export JMX_PORT=9999` in the in the beggining of the `vim /kafka_2.12-2.3.0/bin/kafka-server-start.sh`  
then replace the bellow code in `vim /kafka_2.12-2.3.0/bin/kafka-run-class.sh`  
KAFKA_JMX_OPTS="-Dcom.sun.management.jmxremote=true -Dcom.sun.management.jmxremote.authenticate=false  -Dcom.sun.management.jmxremote.ssl=false -Djava.rmi.server.hostname=localhost -Djava.net.preferIPv4Stack=true"  
this file is called at the end of `kafka-server-start.sh` file.  
the default port taken for kafka gmx is 9999.  
in your system type the followings command :  
`wget https://github.com/yahoo/kafka-manager/archive/master.zip`  
`unzip master.zip`  
`mv kafka-manager-master/ kafka-manager`  
`cd kafka-manager`  
`./sbt clean dist`  
`cd  target/universal/`  
`unzip  kafka-manager-1.1.zip`  
`cd kafka-manager-1.1`  
`./bin/kafka-manager -Dkafka-manager.zkhosts="localhost:2181" -Dhttp.port=16000`  
now port 9000 is given for kafka manager if you dont change it.   
check firewall and than in your chrome go to port 16000 of your server (`...:16000`)  
[link](http://chennaihug.org/knowledgebase/yahoo-kafka-manager/)  
* note : we enable gmx port.