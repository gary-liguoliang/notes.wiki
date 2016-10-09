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

## stop service and double check
```
:stop_service
SETLOCAL
SET _svc= %1
echo stopping %_svc%
sc stop %_svc%

IF %ERRORLEVEL% EQU 0 (
    sc query %_svc% | find "STOPPED"
    IF %ERRORLEVEL% NEQ 0 (	
        CALL: sleep
        rem check status
        sc query %_svc% | find "STOPPED"
    )
)

IF %ERRORLEVEL% EQU 1060 (
	echo 'service doesn't exist, it's fine'
	ver > nul
)
ENDLOCAL & goto:eof

:sleep
ping 127.0.0.1 -n 6 > nul
goto:eof
```

## set system environment variables
```
setx TEST variable/M
```

## copy folder
```
robocopy c:/tmp/sf c:/tmp/dest /MIR
```
return code: `1` - `One of more files were copied successfully.` [robocopy return codes](https://blogs.technet.microsoft.com/deploymentguys/2008/06/16/robocopy-exit-codes/)