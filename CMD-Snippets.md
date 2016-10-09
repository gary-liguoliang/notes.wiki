## error check
```
@echo off
no-existing.exe
IF %ERRORLEVEL% NEQ 0 (ECHO Error:%ERRORLEVEL%) ELSE (ECHO Completed!)
```
output: ```'not-existing.exe' is not recognized as an internal or external command, operable program or batch file.
Error:9009```

shorthand:
```
RMDIR test || Exit /B %ERRORLEVEL%
```

**note**: [not all commands follows the general ERRORLEVEL rules](http://ss64.com/nt/errorlevel.html)

## sleep 5 seconds
```
ping 127.0.0.1 -n 6 > nul
```