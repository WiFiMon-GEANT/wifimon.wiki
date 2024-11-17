This page includes information on how to install Filebeat and stream logs useful for correlating WiFiMon performance measurements with additional information.

## Introduction
To achieve its purpose, correlating user information with network performance data, WiFiMon needs RADIUS and/or DHCP logs to be streamed in an Elasticsearch cluster.

The sources generating log files are a FreeRadius and a DHCP server where Filebeat was installed as an agent. Therefore, the data flow starts with Filebeat collecting log events and forwarding them to Logstash. At Logstash, logs are filtered/enriched according to the needs of WiFiMon, before sending them towards Elasticsearch nodes in the cluster.

## Package Installation
The filebeat package was installed in the DHCP and the FreeRadius server which implements the eduroam Service Provider. For more information see [Repositories for APT and YUM](https://www.elastic.co/guide/en/beats/filebeat/8.11/setup-repositories.html).

All the packages implementing the cluster's components (Elasticsearch, Logstash, Kibana, Filebeat) must be of the same version. The version of the ELK cluster can be easily found from the "Cluster Management" option in Kibana. You should install the appropriate Filebeat package.

All of the following commands should be executed as "root".

## Filebeat Monitoring
Filebeat monitors log files for new content, collects log events, and forwards them to Elasticsearch, either directly or via Logstash. In Filebeat terms one speaks about a) the input which looks in the configured log data locations, b) the harvester which reads a single log for new content and sends new log data to libbeat, and c) the output which aggregates and sends data to the configured output. For more information see [Filebeat overview](https://www.elastic.co/guide/en/beats/filebeat/8.11/filebeat-overview.html).

### Filebeat Configuration
The configuration of Filebeat is done by editing the /etc/filebeat/filebeat.yml file. Filebeat will be configured to forward the data towards Logstash.

#### RADIUS Server
In the following, you are required to insert the FQDN to which the logs will be forwarded. This FQDN is in the form "WAS_HOSTNAME-elastic.WAS_SUFFIX". For example, if the FQDN of the WAS is "was.example.org", you will have to insert "was-elastic.example.org".

The following is the Filebeat configuration on the RADIUS server that forwards data to Logstash:

**/etc/filebeat/filebeat.yml**
~~~
filebeat.inputs:
- type: log
  enabled: true
  paths: /path/to/your/radius_logs
  multiline.pattern: '^[[:space:]]'
  multiline.negate: false
  multiline.match: after
output.logstash:
  hosts: ["WAS_HOSTNAME-elastic.WASSUFFIX:5044"]
  ssl.certificate_authorities: ["/etc/ssl/certs/ca-certificates.crt"]
processors:
- add_fields:
    target: ''
    fields:
      logtype: radius
- drop_fields:
    fields: ['input', 'host', 'agent', 'acs', 'log', 'ecs']
~~~