Reproduce a file
```batch
copy /b /y file1.txt.origin file1.txt
```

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

wmic
```batch
WMIC.exe /OUTPUT:products.txt PRODUCT LIST BRIEF
WMIC.exe /OUTPUT:services.txt SERVICE LIST BRIEF
WMIC.exe /OUTPUT:processes.txt PROcESS LIST BRIEF
WMIC.exe /OUTPUT:startups.txt STARTUP LIST BRIEF
WMIC.exe /OUTPUT:updates.txt QFE LIST BRIEF

rem Set priority to the lowest
WMIC.exe process where name="foo.exe" call setpriority idle
```