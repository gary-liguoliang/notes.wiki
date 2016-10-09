## error check
```
@echo off
no-existing.exe
IF %ERRORLEVEL% NEQ 0 (ECHO Error:%ERRORLEVEL%) ELSE (ECHO Completed!)
```
output: ```'not-existing.exe' is not recognized as an internal or external command, operable program or batch file.
Error:9009```