# Intro

In this tutorial, I would like to explain how easelly is possible to create generic detection script to use with your Configuration Manager deployments. This scripts scans all System and Users Uninstall paths, generates all installed software table and allow you to search for your software by wildcards.

## Script explanation

This script contains several fundamental functions. The first one is `Get-RegValues`. This is standalone function, it takes registry key path as input, loop thought each registry key value and returns results as array. This function is not recursive and do not loop thought possible subkeys, what is in our case is not necessary.

### 1. functions without dependencies (first layer functions)

``` powershell
function Get-RegValues {
    param (
        [string]$RegPath
    )

    $result = New-Object System.Collections.ArrayList

    $regKey = Get-Item -Path $RegPath -ErrorAction SilentlyContinue
    foreach ($keyValueName in $regKey.GetValueNames()) {
        $result.Add([pscustomobject]@{'Path'=$regKey.Name;'Name'=$keyValueName;'Data'=$regKey.GetValue($keyValueName);'Type'=$regKey.GetValueKind($keyValueName)}) | Out-Null
    }

    return $result
}
```

Helper functions are just usefull to beautify the code and write less. `New-UserObject`, `New-WinRegPath`, `InstalledItem` and `New-SWObject` are working in same manner and just creating Power Shell Custom Object with different member names.

``` powershell
function New-UserObject {
    param(
       [string]$UserSID,
       [string]$UserName
    )

    $obj = New-Object -TypeName psobject
    Add-Member -InputObject $obj -Name "UserSID" -MemberType NoteProperty -Value $UserSID
    Add-Member -InputObject $obj -Name "UserName" -MemberType NoteProperty -Value $UserName

    return $obj
}
```

``` powershell
function New-WinRegPath {
    param (
        [string]$Scope,
        [String]$RegPath
    )

    $obj = New-Object -TypeName psobject
    Add-Member -InputObject $obj -Name "Scope" -MemberType NoteProperty -Value $Scope
    Add-Member -InputObject $obj -Name "RegPath" -MemberType NoteProperty -Value $RegPath

    return $obj
}
```

``` powershell
function New-InstalledItem {
    param (
        [string]$Scope,
        [psobject []]$RegValues
    )

    $obj = New-Object -TypeName psobject
    Add-Member -InputObject $obj -Name "Scope" -MemberType NoteProperty -Value $Scope
    Add-Member -InputObject $obj -Name "RegValues" -MemberType NoteProperty -Value $RegValues

    return $obj
}
```

``` powershell
function New-SWObject {
    param(
        [string]$DisplaName,
        [string]$DisplayVersion
        )

    $obj = New-Object -TypeName psobject
    Add-Member -InputObject $obj -Name "DispalyName" -MemberType NoteProperty -Value $DisplaName
    Add-Member -InputObject $obj -Name "DisplayVersion" -MemberType NoteProperty -Value $DisplayVersion

    return $obj
}
```

### 2. functions with dependencies (second layer functions)

Now we are arrived to the more complex, but in the same time more interesting part of this tutorial - core logic. The first function you see is `Get-UninstallKeys`. This functions evaluates operating system architecture and available Users. Based on, it prepares array with all Uninstall paths to retreive all installed software.

>>>
**Get-UninstallKeys** internal dependencies:

* Get-UsersFromHiveList
* New-WinRegPath
>>>

``` powershell
function Get-UninstallKeys {
    $result = New-Object System.Collections.ArrayList

    $result.Add((New-WinRegPath -Scope "Machine" -RegPath "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall")) | Out-Null
    if ($env:PROCESSOR_ARCHITECTURE -eq 'AMD64') {
        $result.Add((New-WinRegPath -Scope "Machine" -RegPath "HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall")) | Out-Null
    }

    foreach($regKey in Get-UsersFromHiveList) {
        $regPath = "registry::HKEY_USERS\$($regKey.UserSID)\Software\Microsoft\Windows\CurrentVersion\Uninstall"
        if (Get-Item -Path $regPath -ErrorAction SilentlyContinue) {
            $result.Add((New-WinRegPath -Scope $regKey.UserName -RegPath $regPath )) | Out-Null
        }
    }

    return $result
}
```

### 3. functions with dependencies (third layer functions)

This part gets all installed programs from retrived uninstall paths.

>>>
**Get-Programs** internal dependencies:

* Get-UninstallKeys
* Get-RegValues
* New-InstalledItem
>>>

``` powershell
function Get-Programs {
    $installedItems = New-Object System.Collections.ArrayList

    foreach ($uninstallPath in Get-UninstallKeys) {
        foreach ($appKeyName in $(Get-Item -Path ($uninstallPath.RegPath) -ErrorAction SilentlyContinue).GetSubKeyNames()) {
            $installedItems.Add((New-InstalledItem -Scope $uninstallPath.Scope -RegValues (Get-RegValues -RegPath "$($uninstallPath.RegPath)\$appKeyName"))) | Out-Null
        }
    }

    $columnNames = New-Object System.Collections.ArrayList
    foreach($installedItem in $installedItems) {
        foreach($regValue in $installedItem.RegValues) {
            if ($regValue.Name -ne "") {
                $columnNames.Add($regValue.Name) | Out-Null
            }
            else {
                $columnNames.Add("WindowsKB") | Out-Null
            }
        }
    }

    $columnNames = $columnNames | Sort-Object | Get-Unique

    $result = New-Object System.Collections.ArrayList
    foreach($installedItem in $installedItems) {

        $itemObj = New-Object -TypeName pscustomobject
        Add-Member -InputObject $itemObj -Name "Scope" -MemberType NoteProperty -Value $installedItem.Scope

        foreach($col in $columnNames) {
            $found = $false
            foreach($regValue in $installedItem.RegValues) {
                if($col -eq $regValue.Name) {
                    Add-Member -InputObject $itemObj -Name $col -MemberType NoteProperty -Value ([string]$regValue.Data) -Force
                    $found = $true
                }

                if($col -eq "WindowsKB" -and $regValue.Name -eq "") {
                    Add-Member -InputObject $itemObj -Name $col -MemberType NoteProperty -Value ([string]$regValue.Data) -Force
                    $found = $true
                }
            }

            if(-not $found) {
                Add-Member -InputObject $itemObj -Name $col -MemberType NoteProperty -Value "" -Force
            }
        }

        $result.Add($itemObj) | Out-Null
    }

    # Uncomment to see all software installed
    # $result | Out-GridView -Wait

    return $result
}
```

### 4. functions with dependencies (fourth layer functions)

Here we search for installed software inside our full installed programs set.

>>>
**Find-Software** internal dependencies:

* Get-Programs
>>>

``` powershell
function Find-Software {
    param(
        [psobject[]]$DetectionRules
    )

    $programs = Get-Programs

    $response = New-Object System.Collections.ArrayList
    foreach($detectionRule in $DetectionRules) {

        $found = $programs | Where-Object { $_.DisplayName -like $detectionRule.DispalyName -and $_.DisplayVersion -like $detectionRule.DisplayVersion -and ($_.Scope -eq "Machine" -or $_.Scope -eq $env:USERNAME) }

        if($($found | Measure-Object).Count -gt 0){
            $response.Add($true) | Out-Null
        }
        else {
            $response.Add($false) | Out-Null
        }
    }

    return $response
}
```

## Put all together

Last step where we set the software to search by DisplayName and DisplayVersion.

>>>
Internal dependencies:

* New-SWObject
* Find-Software
>>>

``` powershell
$detectionRules = New-Object System.Collections.ArrayList

#Detection rule example
$detectionRules.Add((New-SWObject -DisplaName "*Google*" -DisplayVersion "*74.0*")) | Out-Null

$swDetected = @(Find-Software -DetectionRules $detectionRules)
if(-not $swDetected -contains $false) {
   Write-Host "Installed"
}
else {

}
```

>>>
**Note:** Into `if () {} else {}` we put `Write-Host` only when software is detected, the rest of the script has to do not produce any output, as output is used by SCCM to trig **success** state.
>>>

## Conclusions

In this example we have seen how is possible to create very flexible software detection script in powershell for our Configuration Manager infrastructure. Source of this tutoria can be retreived [here ](https://github.com/maks-it/SCCMTips/tree/master/03%20-%20Software%20detection%20script).
