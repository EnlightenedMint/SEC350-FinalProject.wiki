Use blumira poshim to install syslog and automate log collection. 

`https://www.blumira.com/integration/poshim-automate-windows-log-collection/`

***


Create sidecar and sidecar config similar to winlogbeat lab. 

![image](https://user-images.githubusercontent.com/70814400/167204770-bf055aea-18f6-465d-bcb0-38717437f2a8.png)
![image](https://user-images.githubusercontent.com/70814400/167204799-9f7f015d-4e57-4d79-8a4b-7da1d309d279.png)
![image](https://user-images.githubusercontent.com/70814400/167204823-a379b07d-edd5-4d68-ae2a-c81dbc6cd9de.png)

`./sidecar.exe /S -SERVERURL=http://log01:9000/api -APITOKEN=yourapitoken`

```
cd 'C:\Program Files\Graylog\sidecar\'
./graylog-sidecar.exe -service install
./graylog-sidecar.exe -service start

```

![image](https://user-images.githubusercontent.com/70814400/167204957-33c6a008-0246-4210-a14c-ad3ee1df887a.png)

```
# Needed for Graylog
fields_under_root: true
fields.collector_node_id: ${sidecar.nodeName}
fields.gl2_source_collector: ${sidecar.nodeId}

output.logstash:
   hosts: ["log01:5044"]
path:
  data: C:\Program Files\Graylog\sidecar\cache\winlogbeat\data
  logs: C:\Program Files\Graylog\sidecar\logs
tags:
 - windows
winlogbeat:
  event_logs: Security
```

Change the winlogbeat configuration so that winlogbeat extracts the logs from sysmon's reports in event viewer:

`https://www.elastic.co/guide/en/beats/winlogbeat/current/configuration-winlogbeat-options.html`

- Change final line in winlogbeat from:

```
winlogbeat:
  event_logs:
   - name: Security
```

to: 
```
winlogbeat:
  event_logs:
   - name: Microsoft-Windows-Sysmon/Operational
```


***
Set up authentication stream in Graylog (Check 'remove matches from all messages stream')

Create a rule set and use desired event IDs in link below.

Event IDs: `https://docs.microsoft.com/en-us/sysinternals/downloads/sysmon#events`

![image](https://user-images.githubusercontent.com/70814400/167207595-37a09e6a-fe72-4109-bd71-479c51845e22.png)

Create dashboard to display desired information.
