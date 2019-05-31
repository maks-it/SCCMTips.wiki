# Intro

This tutorial describes the standardstandard application script installer creation and integration flow into Configuration Manager.

## Application namig

To be able to identify easelly your package inside Configuration Manager I propose to adapt following naming convention, which is pretty standard:

`Manufacturer`_`Name`_`Version`_(`OperatingSystem`)_(`Architecture`)_`Lang`_`AppVersion`

**Where:**

* `Manufacturer` -  Name: Microsoft, Google, SAP…
* `Name` - Name: Teams, Office, Chrome…
* `OS` - **Optional**. Operating System name, should added only if targeting particular operating system. Example: W7, W10...
* `Arch` -  **Optional**. Operating system architecture added only if targeting particular operating system architecture - x86 or x64. If both it's not specified
* `Version` - Application version
* `Lang` - is the standard [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language ID, in case of Multi language interface use `MUI` instead.
* `AppVersion` - is the progressive number that starts, for example from "01". It's usefull in case you need to create antoter install app scenario

## Let's start to create our Power Shell Edges Breaking Installer

We begin to create our silent installer not into Configuration Manager, but on your workstation desktop!

Create the folder and name it according alredy described naming rule, in this directory create `Configs`, `Installers` and `Scripts` subfolders. Add also 3 batch files `Install.cmd`, `Uninstall.cmd` and `SInstall.cmd`,`SUninstall.cmd`.

Resulting folder structure:

``` cmd
`Manufacturer`_`Name`_`Version`_(`OperatingSystem`)_(`Architecture`)_`Lang`_`AppVersion`
├── Configs
├── Installers
├── Install.cmd
└── Uninstall.cmd
```

**Where:**

* `Install.cmd` - will be in charge to install application silently, but in the way to allow user to interract with installation process, thought popup window or something else.
* `Install.cmd` - will be in charge to install your application without interracting with user.
* `Uninstall.cmd` - is just silent uninstall without interracting with user.

### 1. Create Application with the same name into SCCM and add PKG- prefix

![2019-03-04_105552](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_105552.png)

### 2. Select `Manually specify the application information`, then Next

![2019-03-04_111518](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_111518.png)

### 3. Fill all marked fields

![2019-03-04_112144](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_112144.png)

>>>
Name: Corresponds to the Package name - PKG-Manufacturer_AppName_AppVersion_(OS)_(Arch)_Lang_PkgProgNum

Publisher: Full publisher name

Software version: Full software version
>>>

### 4. Fill all marked fields

![2019-03-04_112501](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_112501.png)

>>>
Selected language: Always English (default)

Localized application name: Corresponds to the Package name - Manufacturer_AppName_AppVersion_(OS)_(Arch)_Lang_PkgProgNum
>>>

### 5. Bypass deployment creation for the moment

![2019-03-04_112605](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_112605.png)

### 6. Check the summary, then Next

![2019-03-04_112620](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_112620.png)

### 7. Check completion, then Next

![2019-03-04_113009](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_113009.png)

## Create SCCM Deployment by finding newly created application, right click, then Properties

![2019-03-04_130912](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_130912.png)

### 1. Find tab `Deployment Types` and Add new deployment

![2019-03-04_114739](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_114739.png)

### 2. Select `Manually specify the deployment type information`, then fill all marked fields

![2019-03-04_114934](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_114934.png)

>>>
Type: Script Installer
>>>

### 3. Fill all marked fields

![2019-03-04_115109](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_115109.png)

>>>
Name: Install-Manufacturer_AppName_AppVersion_(OS)_(Arch)_Lang_PkgProgNum
>>>

![2019-03-04_115449](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_115449.png)

>>>
Content location

Installation program: "SilentRun.exe" -FileName Install.cmd -Timeout 180 -Silent

Uninstall program: "SilentRun.exe" -FileName Uninstall.cmd -Timeout 180 -Silent

P.S. adjust -Timeout according your needs
>>>

### 5. Set `Software detection script`

![2019-03-04_115707](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_115707.png)

### 6. Specify PowerShell

![2019-03-04_115735](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_115735.png)

### 8. Setup for installers without user interaction. Fill all marked fields

![2019-03-04_123955](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_123955.png)

>>>
Installation behavior: Install for system

Logon requirement: Whether or not a user is logged on

Installation program visibility: Normal (as SilentRun.exe duing the trick to hide thread)

Maximum allowed run time (minutes): Should be 10/20 minutes more than -Timout set for SilentRun.exe
>>>

### 9. Setup for installers with user interaction. Fill all marked fields

![2019-03-04_124035](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_124035.png)

>>>
Installation behavior: Install for system

Logon requirement: Only when user is logged on

Installation program visibility: Normal (as SilentRun.exe duing the trick to hide thread)

Allow users to view and interact with the program installation: Should be checked.

Maximum allowed run time (minutes): Should be 10/20 minutes more than -Timout set for SilentRun.exe
>>>

### 10. Set additional requirements if needed

![2019-03-04_124125](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_124125.png)

### 11. Set dependencies if needed

![2019-03-04_124152](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_124152.png)

### 12. Check the summary, then Next

![2019-03-04_124223](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_124223.png)

### 13. Check completion, then Next

![2019-03-04_124330](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_124330.png)

### Distribute Package

![2019-03-04_155256](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_155256.png)

![2019-03-04_155650](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_155650.png)

![2019-03-04_155745](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_155745.png)

![2019-03-04_160244](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_160244.png)

![2019-03-04_160326](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_160326.png)

![2019-03-04_160402](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_160402.png)

## Deploy Package

### 1. Create collection limited to few testing machines into the following path

``` cmd
Device Collections
├── ...
├── Packaging
└── ...
```

![2019-03-04_161722](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_161722.png)

![2019-03-04_161805](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_161805.png)

>>>
Collection should be named as the Package in addition with the planned deployment date:

Name: PKG-Manufacturer_AppName_AppVersion_(OS)_(Arch)_Lang_PkgProgNum-MMddyyyy
>>>

![2019-03-04_163130](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_163130.png)

![2019-03-04_163307](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_163307.png)

![2019-03-04_163431](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_163431.png)

![2019-03-04_163505](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_163505.png)

![2019-03-04_163542](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_163542.png)

![2019-03-04_163615](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_163615.png)

![2019-03-04_164847](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_164847.png)

![2019-03-04_164943](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_164943.png)

### 2. Now proceed to deployment

![2019-03-04_172209](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_172209.png)
![2019-03-04_172512](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_172512.png)
![2019-03-04_172608](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_172608.png)
![2019-03-04_172723](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_172723.png)
![2019-03-04_172825](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_172825.png)
![2019-03-04_172923](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_172923.png)
![2019-03-04_173008](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_173008.png)
![2019-03-04_173029](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_173029.png)
![2019-03-04_173046](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_173046.png)
![2019-03-04_173156](images/c742ff62f9d64eadbe7eb20915e5620a/2019-03-04_173156.png)

## Package integration into SCCM Production environment

Is the same like *Package Integration into SCCM Testinge environment*, except the package is placed into different Packaging Repository, and application is placed into the root instead of the Packaging folder:

``` cmd
Application Management
├── Applications
└── ...
```

## PackagingTool Self Integration

Packaging tool has capabilities to self integrate into SCCM environment.

## Package self integration into SCCM Testing environment

You can also use `SCCMIntegration_Testing.cmd` to self integrate the package:

``` cmd
Manufacturer_AppName_AppVersion_(OS)_(Arch)_Lang_PkgProgNum
├── ...
├── FactoryTools
|   ├── ...
|   ├── 5 - SCCMIntegration_Testing.cmd
|   └── ...
└── ...
```

>>>

SCCMIntegration_Testing.cmd

``` cmd
powershell.exe -ExecutionPolicy Bypass -File "%~dp0..\Scripts\StartScript.ps1" -SCCMFactory -Testing
pause
```
>>>

## Package self integration into SCCM Production environment

You can also use `SCCMIntegration_Production.cmd` to self integrate the package:

``` cmd
Manufacturer_AppName_AppVersion_(OS)_(Arch)_Lang_PkgProgNum
├── ...
├── FactoryTools
|   ├── ...
|   └── 6 - SCCMIntegration_Production.cmd
└── ...
```

>>>
SCCMIntegration_Production.cmd

``` cmd
powershell.exe -ExecutionPolicy Bypass -File "%~dp0..\Scripts\StartScript.ps1" -SCCMFactory -Production
pause
```
>>>