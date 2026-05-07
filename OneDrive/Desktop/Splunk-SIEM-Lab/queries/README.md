# Splunk SIEM Lab

## Features
- Failed Login Detection
- EventCode Analysis
- Web Traffic Analysis
- HTTP Error Detection
- Threat Hunting

## Tools Used
- Splunk Enterprise
- Windows Event Logs
- Apache Logs

## Example SPL Query

```spl
index=* sourcetype="WinEventLog:Security" EventCode=4625
| stats count by Source_Network_Address
