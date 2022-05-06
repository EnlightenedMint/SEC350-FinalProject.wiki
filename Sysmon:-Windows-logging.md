Use blumira poshim to install syslog and automate log collection. 

`https://www.blumira.com/integration/poshim-automate-windows-log-collection/`

Create sidecar and sidecar config similar to winlogbeat lab. 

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