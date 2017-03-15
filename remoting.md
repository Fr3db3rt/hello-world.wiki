# Powershell remoting

To enable PowerShell Remoting, run the following command on remote machine:  

`Enable-PSRemoting -Force`  

This command starts the WinRM service, sets it to start automatically with your system, and creates a firewall rule that allows incoming connections.  
The -Force part of the command tells PowerShell to perform these actions without prompting you for each step.