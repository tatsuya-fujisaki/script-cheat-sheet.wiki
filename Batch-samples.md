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

# Run Visual Studio CLI tools

nuget
```batch
rem Place this batch file in a folder where a solution file exists or nuget throws an error.
nuget.exe restore

call "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\Tools\LaunchDevCmd.bat"

set Project=Project1
set AssemblyName=Assembly1
set AssemblyVersion=2020.1.1.0
set ClickOncePublishVersion=2020.1.1.0
set ClickOnceProductName=Product1

MSBuild.exe %Project%\%Project%.csproj "/p:Configuration=Release;AssemblyName=%AssemblyName%;AssemblyVersion=%AssemblyVersion%;ProductName=%ClickOnceProductName%;ApplicationVersion=%ClickOncePublishVersion%" /t:publish /v:m /m /nologo

explorer.exe %Project%\bin\Release\app.publish
```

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

ildasm
```batch
call "C:\Program Files (x86)\Microsoft Visual Studio\2017\Community\Common7\Tools\LaunchDevCmd.bat"

rem Output in HTML rather than GUI because the former is in color whereas the latter is in black and white.
ildasm.exe /nobar /source /html /out=%~n1.html %1

start %~n1.html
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