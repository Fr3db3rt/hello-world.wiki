# Powershell remoting

## Workgroup setup: To enable PowerShell Remoting

###  Run the following command on both machines:  

`Enable-PSRemoting -Force`  

* This command  
    - starts the WinRM service  
    - sets it to start automatically with your system  
    - creates a firewall rule that allows incoming connections.  
* The -Force part of the command tells PowerShell to perform these actions without prompting you for each step.  


### On both computers configure the TrustedHosts setting:

`Set-Item wsman:\localhost\client\trustedhosts *`  

*  The computers will trust each other. 
    - On a trusted home network, this command allow any computer to connect.
* To restrict computers  replace the * with a comma-separated list of IP addresses or computer names.

### On both computers, restart the WinRM service

`Restart-Service WinRM`  

