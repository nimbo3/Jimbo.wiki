# Joojle search engine
Collaborators:
- [Seyyed Mohammad Sadegh Keshavarzi](https://github.com/smska)
- [Seyyed Alireza Hosseini](https://github.com/seyedalireza)
- [Ali Aliabadi](https://github.com/ali-aliabadi)
- [Ali Shirmohammadi](https://github.com/alishirmohammadi)


## Project modules:  
- commons (common modules)  
- crawler  
- es_page_processor (process pages for elasticSearch)  
- page_processor (process pages for hbase)  
- search api

## Build with :  
- [Spark](https://spark.apache.org/)         - Used to run mapReduce  
- [Kafka](https://github.com/nimbo3/Jimbo/wiki/installing-kafka-and-yahoo-kafka-manager)         - A distributed queue that contains 3 main topic (links, page for hbase, page for elasticsearch)  
- [ElasticSearch](https://github.com/nimbo3/Jimbo/wiki/Installing-elasticsearch-and-kibana) - Used to store data and run search queries  
- [Redis](https://redis.io/)         - Used to check politeness for domains and check to reduce updating pages for page_processors  
- [HBase](https://github.com/nimbo3/Jimbo/wiki/HBase-setup)         - Used to store data about links of a page and anchor
- [DropWizard](https://metrics.dropwizard.io/4.0.0/getting-started.html)    - Used to monitoring java programs  
- [JSoup](https://jsoup.org/)         - Used to parse the pages  
- [Jackson](https://github.com/FasterXML/jackson)       - Used to serialize and deserialization page class  
- [Maven](https://maven.apache.org/)         - Dependency Management  
- [Zookeeper](https://github.com/nimbo3/Jimbo/wiki/Set-up-zookeeper)     - Used for managing hbase and kafka
- [Hadoop](https://github.com/nimbo3/Jimbo/wiki/setup-a-hadoop-cluster)        - Used for using proper file system



### Joojle search engine &copy; 2019