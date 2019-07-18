you should installed Java before starting

## first, download an appropriate version of Hadoop:
### for each node:
`cd ~/  ` 
`$ wget http://mirror.cc.columbia.edu/pub/software/apache/hadoop/common/hadoop-2.7.1/hadoop-2.7.1.tar.gz  `
`$ sudo tar vxzf hadoop-2.7.1.tar.gz -C /usr/local  `
`$ cd /usr/local  `
`$ sudo mv hadoop-2.7.1 hadoop  `
`$ sudo chown -R hadoop:hadoop hadoop  `
`$ sudo chown -R hadoop:hadoop /home/hadoop/mydata/hdfs  `
`$ cd`

## then (add Hadoop variables) :
### for each node:
`echo "  
export JAVA_HOME=/usr/lib/jvm/jdk/  
export HADOOP_HOME=/usr/local/hadoop  
export PATH=$PATH:$HADOOP_HOME/bin  
export PATH=$PATH:$HADOOP_HOME/sbin  
export HADOOP_MAPRED_HOME=$HADOOP_HOME  
export HADOOP_COMMON_HOME=$HADOOP_HOME  
export HADOOP_HDFS_HOME=$HADOOP_HOME  
export YARN_HOME=$HADOOP_HOME  
" >> /home/hadoop/.bashrc`  

## Hadoop Configuration:

From the directory $HADOOP_HOME/etc/hadoop we will configure:
hadoop-env.sh
core-site.xml
hdfs-site.xml
mapred-site.xml
yarn-site.xml
masters
slaves

### hadoop-env.sh
change JAVA_HOME;

### core-site.xml

`<configuration>  ` 
`<property>  `
 `<name>fs.default.name</name>  `
 `<value>hdfs://hadoop-master:9000</value>  `
`</property>  `
`</configuration>`  

### hdfs-site.xml

`<configuration>  
<property>  
 <name>dfs.replication</name>  
 <value>1</value>  
 <description>default value is 3. It is the number of replicated files across HDFS</description>  
</property>  
<property>  
 <name>dfs.namenode.name.dir</name>  
 <value>file:/home/hadoop/mydata/hdfs/namenode</value>  
</property>  
<property>  
 <name>dfs.datanode.data.dir</name>  
 <value>file:/home/hadoop/mydata/hdfs/datanode</value>  
</property>  
<property>  
 <name>dfs.http.address</name>  
 <value>hadoop-master:50070</value>  
  <description>Enter your Primary NameNode hostname for http access.</description>  
 </property>  
 <property>  
  <name>dfs.secondary.http.address</name>  
  <value>hadoop-slave1:50090</value>  
  <description>Optional. Only if you want you sec. name node to be on specific node</description>  
 </property>  
</configuration>`  

### mapred-site.xml

`<configuration>  
 <property>  
  <name>mapreduce.framework.name</name>  
  <value>yarn</value>  
 </property>  
</configuration>`  

### yarn-site.xml

`<configuration>  
 <property>  
  <name>mapreduce.framework.name</name>  
  <value>yarn</value>  
 </property>  
 </configuration>`  


### masters

`hadoop-master`

### slaves

`hadoop-slave1  
hadoop-slave2  
hadoop-slave3`


## Setup passwordless SSH between all nodes:
## then From all the core nodes, prepare the directories:

`$ mkdir -p /home/hadoop/mydata/hdfs/datanode  
$ sudo mkdir /usr/local/hadoop  
$ chown -R hadoop:hadoop /home/hadoop/mydata/hdfs  
$ sudo chown -R hadoop:hadoop /usr/local/hadoop`  

Format the Namenode:

`$ hdfs namenode -format`  

## Start Hadoop:

Start off with starting start-dfs.sh and once that is up, you can start start-yarn.sh and mr-jobhistory-daemon.sh:

`$ start-dfs.sh  
$ start-yarn.sh  
$ mr-jobhistory-daemon.sh start historyserver`  