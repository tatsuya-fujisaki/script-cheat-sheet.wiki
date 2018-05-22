Find available Wi-Fi
```batch
netsh.exe wlan show network
```

Find open ports
```batch
rem Open UDP ports are displayed with "*:*"
NETSTAT.EXE -an | findstr "ESTABLISHED LISTENING *:*" | sort
```

netstat
```batch
rem -a ... shows listening ports
rem -b ... shows process names
rem -f ... shows with FQDN
rem -o ... shows process IDs

NETSTAT.EXE -abfo
```