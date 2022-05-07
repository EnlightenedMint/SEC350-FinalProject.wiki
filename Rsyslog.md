touch /etc/rsyslog.d/sec350.conf

echo auth,authpriv,* @172.16.200.11:1514;RSYSLOG_SyslogProtocol23Format

This should send logs to Graylog on port 1514 in a specific format. Repeat for any linux system.