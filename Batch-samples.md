# Run built-in executables

Run a batch file in a UNC path
```batch
rem Pushd %~dp0 rather than %cd% because %cd% defaults to C:\Windows when the script is on a UNC path.
rem Here, %~dp0 and %cd% are as follows.
rem %~dp0 = \\Foo\Bar
rem %cd% = C:\Windows
pushd %~dp0

rem After this line, use %cd% rather than %~dp0 here because %cd is the real path.
rem Here, %~dp0 and %cd% are as follows.
rem %~dp0 = \\Foo\Bar
rem %cd% = Z:\\Bar
```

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

# Run .net executables

dumpbin
```batch
rem dumpbin.exe is part of C++ toolset that is an optional component of Visual Studio.
call "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\Tools\LaunchDevCmd.bat"

dumpbin.exe /headers %* | findstr /i .pdb
```

gacutil
```batch
call "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\Tools\LaunchDevCmd.bat"

rem Print all DLLs in the global assembly cache.
gacutil.exe /l
```

# Run third-party executables

imagemagick
```batch
rem Convert .png to .ico
magick.exe foo.png foo.ico

rem Horizontally merge two images
magick.exe convert +append left.jpg right.jpg result.jpg

rem Vertically merge two images
magick.exe convert -append top.jpg bottom.jpg result.jpg

rem Merge three images
magick.exe convert +append upper-left.jpg upper-right.jpg temp.jpg
magick.exe convert -append temp.jpg lower-left.jpg result.jpg
```