# Troubleshoot Powershell Remoting

## Check Proxy settings  

`netsh winhttp show proxy`

* **_Achtung, die Verbindung läuft über HTTP(S)!_**

## TrustedHosts abfragen

`C:\windows\system32>winrm get winrm/config`  

     C:\windows\system32>winrm get winrm/config/Client  
     Client  
         NetworkDelayms = 5000  
         URLPrefix = wsman  
         AllowUnencrypted = false  
         Auth  
             Basic = true  
             Digest = true  
             Kerberos = true  
             Negotiate = true  
             Certificate = true  
             CredSSP = false  
        DefaultPorts  
             HTTP = 5985  
             HTTPS = 5986  
        TrustedHosts = vws-lanm-wiki1  

### TrustedHosts hinzufügen (-Concatenate)

`Set-Item WSMan:\localhost\Client\TrustedHosts -Value sv-2012-core -Concatenate`  
or  
`Set-Item WSMan:\localhost\Client\TrustedHosts -Value *`  

