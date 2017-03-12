    `Win32_Product -serverName $env:computername -displayName 'zip'`  

    `$regSearch = 'Software\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall'`  

    `Function Win32_Product
      {
      Param ([string]$serverName, [string]$displayName)
      Try
        {
        $reg = [Microsoft.Win32.RegistryKey]::OpenRemoteBaseKey('LocalMachine', $serverName)
        $regKey = $reg.OpenSubKey($regSearch)
        If ($regKey)
          {
          [array]$keyVal = $regKey.GetSubKeyNames()
          }
        }
        Catch
          {
          Return $null
          }  
          $found = $false
          If (($regKey) -and ($keyVal.Count -gt 0)) 
          {
          ForEach ($app In $keyVal)
            {
            $appKey = $regKey.OpenSubKey($app).GetValue('DisplayName')
            If ($appKey -like ('*' + $displayName + '*'))
              {
              $found = $true
              [string]$verCheck = $regKey.OpenSubKey($app).GetValue('DisplayVersion')
              If (-not $verCheck)
                {
                $verCheck = '0.1'
                }
              }
            }
            If ($found -eq $false)
              {
              If ($regSearch -like '*Wow6432Node*') 
                {
                $regSearch = $regSearch.Replace('Wow6432Node', '')
                $verCheck = Win32_Product -serverName $serverName -displayName $displayName
                }
                Else
                  {
                  $verCheck = $null
                  }
                }
              }
              Else
                {
                $verCheck = $null
                }
                $regKey.Close()
                $reg.Close()
                Return $verCheck
              }`   

