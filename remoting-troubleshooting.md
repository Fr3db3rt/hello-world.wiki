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


### Check listener configuration

`winrm enumerate winrm/config/listener`  

    Listener
        Address = *
        Transport = HTTP
        Port = 5985
        Hostname
        Enabled = true
        URLPrefix = wsman
        CertificateThumbprint
        ListeningOn = 127.0.0.1, 169.254.73.201, 169.254.198.41, 172.18.250.7, ::1, fe80::5efe:169.254.73.201%26, fe80::5efe:172.18.250.7%18, fe80::3096:7fc7:fa95:7091%23, fe80::4946:9cd1:aef5:49c9%19, fe80::a59f:f536:4634:c629%5  



