## Step 1 — Installing and Configuring Elasticsearch

To begin, run the following command to import the Elasticsearch public GPG key into APT:
```
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
```
Next, add the Elastic source list to the sources.list.d directory, where APT will look for new sources:
```
echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list
```
Next, update your package lists so APT will read the new Elastic source:

```
sudo apt-get update
```
Then install Elasticsearch with this command:
```
sudo apt-get install elasticsearch
```

Once Elasticsearch is finished installing, use your preferred text editor to edit Elasticsearch's main configuration file, `elasticsearch.yml`. Here, we'll use `vim`:
```
sudo vim /etc/elasticsearch/elasticsearch.yml
```

Elasticsearch listens for traffic from everywhere on port `9200`. You will want to restrict outside access to your Elasticsearch instance to prevent outsiders from reading your data or shutting down your Elasticsearch cluster through the REST API. Find the line that specifies `network.host`, uncomment it, and replace its value with `localhost` so it looks like this:
```

. . .
network.host: localhost
. . .

```
  
You have to set `cluster.name`, `node.name` in elasticsearch.yml and `-Xms#g` and `-Xmx#g` in jvm.options
  
Save and close `elasticsearch.yml` by pressing `Esc`, followed by `:wq` and then `ENTER` if you're using `vim`. Then, start the Elasticsearch service with `systemctl`:
```
sudo systemctl start elasticsearch
```
Next, run the following command to enable Elasticsearch to start up every time your server boots:

```
sudo systemctl enable elasticsearch
```
   
   
You can test whether your Elasticsearch service is running by sending an HTTP request:
```
curl -X GET "localhost:9200"
```

You will see a response showing some basic information about your local node, similar to this:
```
{
  "name" : "DX2KuVz",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "Mscq8fVcR5-xgxFB3l35lg",
  "version" : {
    "number" : "6.5.0",
    "build_flavor" : "default",
    "build_type" : "deb",
    "build_hash" : "816e6f6",
    "build_date" : "2018-11-09T18:58:36.352602Z",
    "build_snapshot" : false,
    "lucene_version" : "7.5.0",
    "minimum_wire_compatibility_version" : "5.6.0",
    "minimum_index_compatibility_version" : "5.0.0"
  },
  "tagline" : "You Know, for Search"
}
```
Now that Elasticsearch is up and running, let's install Kibana, the next component of the Elastic Stack.

***

## Step 2 — Installing and Configuring the Kibana Dashboard
According to the official documentation, you should install Kibana only after installing Elasticsearch. Installing in this order ensures that the components each product depends on are correctly in place.

Because you've already added the Elastic package source in the previous step, you can just install the remaining components of the Elastic Stack using APT:
```
sudo apt-get install kibana
```
Then enable and start the Kibana service:
```
sudo systemctl enable kibana
sudo systemctl start kibana
```
Because Kibana is configured to only listen on localhost, we must set up a reverse proxy to allow external access to it. We will use Nginx for this purpose, which should already be installed on your server.


Install and configure proxy server with Nginx:

```
sudo apt-get update
sudo apt-get install nginx
```
When you have fulfilled these requirements, you can continue on with this guide.
Edit nginx sites-available file:
```
sudo vim /etc/nginx/sites-available/default
```
write the following code in file and save it:
```
server {
    listen 5602;

    server_name _;

    auth_basic "Restricted Access";
    auth_basic_user_file /etc/nginx/htpasswd.users;


    location / {
        proxy_pass http://localhost:5601;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```
Then check the configuration for syntax errors:
```
sudo nginx -t
```
  
  
Then create new user for accessing Kibana with Nginx proxy:
```
sudo apt-get update
sudo apt-get install apache2-utils
touch /etc/nginx/htpasswd.users
htpasswd /etc/nginx/htpasswd.users [username]
```
enter password and press enter to create user.
  
If any errors are reported in your output, go back and double check that the content you placed in your configuration file was added correctly. Once you see syntax is ok in the output, go ahead and start the Nginx service:
```
sudo systemctl enable nginx
sudo systemctl start nginx
```

then allow access port 5602 in firewall:
```
ufw allow from x.x.x.x to any port 5602
```


Adapted from this link: [How To Set Up Nginx Server Blocks (Virtual Hosts) on Ubuntu 14.04 LTS](https://www.digitalocean.com/community/tutorials/how-to-install-elasticsearch-logstash-and-kibana-elastic-stack-on-ubuntu-16-04)   
