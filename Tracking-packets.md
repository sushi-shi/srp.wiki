Wireguard can be used to filter packets by IP address, which should be enough __when__ you know the IP address, but to just track all packets done by the executable another tool needs to be used named Microsoft Message Analyzer.

To track messages done by a process with a specific pid (in the example `pid == 1200`)
Use this filter:
```
etw.EtwProviderMsg.EventRecord.Header.ProcessId == 1220
```
![image](https://github.com/user-attachments/assets/bdaa5a28-8b27-4832-a133-1e9ed3802bad)


@TODO: Add here other helpful things related to Wireguard/MMA