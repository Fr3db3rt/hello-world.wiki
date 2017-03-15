# Powershell remoting

***

## Workgroup setup: To enable PowerShell Remoting

***

###  Run the following command on both machines:  

`Enable-PSRemoting -Force`  

* This command  
    - starts the WinRM service  
    - sets it to start automatically with your system  
    - creates a firewall rule that allows incoming connections.  
* The -Force part of the command tells PowerShell to perform these actions without prompting you for each step.  

***

### On both computers configure the TrustedHosts setting:

`Set-Item wsman:\localhost\client\trustedhosts *`  

*  The computers will trust each other. 
    - On a trusted home network, this command allow any computer to connect.
* To restrict computers  replace the * with a comma-separated list of IP addresses or computer names.

***

### On both computers, restart the WinRM service

`Restart-Service WinRM`  

***

### Testing the Connection
* On computer you want to access the remote system **from**:
    - use **_Test-WsMan cmdlet_** to test your configuration. 

`Test-WsMan COMPUTER`  
    replacing COMPUTER with the name of your remote computer

* This command tests  
    - whether the WinRM service is running on the remote computer 
    – if it completes successfully, you’ll know that WinRM is enabled and 
    - the computers can communicate with each other. Use the following cmdlet

    If the command completes successfully, you’ll see information about the remote computer’s WinRM service in the window.  
    If the command fails, you’ll see an error message instead.  


***

#### Access full PowerShell sessions on remote Windows systems.  

`Enter-PSSession -ComputerName COMPUTER`

    - It’s similar to SSH for accessing remote terminals on other operating systems.  


***

#### Executing a Remote Command  

* To run a command on the remote system, use the Invoke-Command cmdlet.  

`Invoke-Command -ComputerName COMPUTER -ScriptBlock { COMMAND } -credential USERNAME`

    - COMPUTER represents the computer’s name
    - COMMAND is the command you want to run
    - USERNAME is the username you want to run the command as on the remote computer  
    - You’ll be prompted to enter a password for the username.

* For example, to view the contents of the C:\ directory on a remote computer named Monolith as the user Chris, we could use the following command:

`Invoke-Command -ComputerName Monolith -ScriptBlock { Get-ChildItem C:\ } -credential chris`

***

* [PowerShell remoting-troubleshooting](https://github.com/Fr3db3rt/hello-world/wiki/remoting-troubleshooting) 

