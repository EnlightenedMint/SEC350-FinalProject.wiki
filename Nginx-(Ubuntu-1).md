Setup: 

sudo apt update -> apt install nginx

sudo ufw app list -> sudo ufw allow 'Nginx HTTP' -> sudo ufw status -> sudo ufw enable

sudo systemctl status nginx -> vi /var/www/html/index.html -> restart nginx

auth,authpriv.*@172.16.200.10:1514;RSYSLOG_SyslogProtocol23Format >> /etc/rsyslog.d/sec350.conf -> restart syslog

Http logs: 

Resource: `https://scriptingis.life/NGINX-Syslog-Graylog/`

Edit `/etc/nginx/nginx.conf` -> add to Logging settings section
```
log_format graylog_json escape=json '{ "nginx_timestamp": "$time_iso8601", '
       '"remote_addr": "$remote_addr", '
       '"connection": "$connection", '
       '"connection_requests": $connection_requests, '
       '"pipe": "$pipe", '
       '"body_bytes_sent": $body_bytes_sent, '
       '"request_length": $request_length, '
       '"request_time": $request_time, '
       '"response_status": $status, '
       '"request": "$request", '
       '"request_method": "$request_method", '
       '"host": "$host", '
       '"upstream_cache_status": "$upstream_cache_status", '
       '"upstream_addr": "$upstream_addr", '
       '"http_x_forwarded_for": "$http_x_forwarded_for", '
       '"http_referrer": "$http_referer", '
       '"http_user_agent": "$http_user_agent", '
       '"http_version": "$server_protocol", '
       '"remote_user": "$remote_user", '
       '"http_x_forwarded_proto": "$http_x_forwarded_proto", '
       '"upstream_response_time": "$upstream_response_time", '
       '"nginx_access": true }';

access_log syslog:server=log01:12401 graylog_json;

access_log /var/log/nginx/access.log;
error_log /var/log/nginx/error.log;

```

!!Add port 12401 to log01!!

Download and upload content pack to graylog: `https://raw.githubusercontent.com/scriptingislife/graylog-content-pack-nginx-syslog/main/content_pack.json`

![image](https://user-images.githubusercontent.com/70814400/167224970-150b05f2-2b8b-4967-b670-c86149ace236.png)
