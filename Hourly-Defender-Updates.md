# Hourly Defender Updates

* Unattended Windows Updates should be turned off on Windows Server 2016 HyperV Systems. 

* However, Defender Updates should continue once an hour with scheduled tasks.

Program:
"C:\Program Files\Windows Defender\MpCmdRun.exe"
with parameter:
-signatureUpdate