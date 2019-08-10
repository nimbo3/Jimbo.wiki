1. [Install Docker](https://github.com/nimbo3/Jimbo/wiki/Installing-Docker-on-Ubuntu)  
2. Run the following commands:  
```
docker pull justwatch/elasticsearch_exporter:1.1.0
docker run --rm -p 9114:9114 justwatch/elasticsearch_exporter:1.1.0
```
You can add the `-d` option to run the container in background  
  
---
**Note**: The exporter must be run where an instance of ES is running