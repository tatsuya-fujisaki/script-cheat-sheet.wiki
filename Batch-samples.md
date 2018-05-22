* Find available Wi-Fi
```batch
netsh.exe wlan show network
```
* Find open ports
```batch
rem Open UDP ports are displayed with "*:*"
NETSTAT.EXE -an | findstr "ESTABLISHED LISTENING *:*" | sort
```