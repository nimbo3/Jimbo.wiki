1. Download [Prometheus JMX Exporter](https://github.com/prometheus/jmx_exporter)  
2. Create a (possibly empty) .yaml config file
3. Add `-javaagent:/path/jmx_prometheus_javaagent-VERSION.jar=PORT:/path/CONFIG_FILE.yaml` to HBASE_OPTS in hbase-env.sh
4. Add a job to Prometheus configs under `scrape-configs`  
```
- job_name: 'JOB_NAME'
    static_configs:
      - targets: ['IP:PORT']
```  
5. In Grafana, add Prometheus as a data source under "Data Sources" in "Configuration" tab (enter the IP:PORT (default 9090) of the server on which Prometheus is running as the URL)
6. Enter the name of the desired parameter as the Prometheus query when creating visualisations