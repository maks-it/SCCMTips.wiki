# Intro

Let's suppose that we need to have refreshed data about some critical for your enterprise software daily. How is it possible to achieve?

Known and normally suggested solutions around the internet propose to schedule daily Hardware Inventory cycle and disable Software Inventory, as according to them it's useless. I'm not agree and in this tutorial I try to explain why.

## Hardware Inventory approach

Hardware Inventory scanning system registry to retrieve installed software

64 bit software on 64 bit OS, or 32 bit software on 32 bit OS

``` registry
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall
```

32 bit software on 64 bit OS

``` registry
HKLM\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall
```

and places data into following views:

|SQL View|Description|
|---|---|
|v_GS_ADD_REMOVE_PROGRAMS| details about 32-bit Add/Remove Programs data for computers.|
|v_GS_ADD_REMOVE_PROGRAMS_64|Provides details about 64-bit Add/Remove Programs data for computers.|

## Software Inventory approach

Software inventory works slightly different - it just scans all files on client computer, scan could be performed into specific location or whole machine.

It's necessary to be careful, as wrong setup will slowdown client machine and jam your network traffic.

Scan results will be possible to retrieve into these SQL views:

|SQL View|Description|
|---|---|
|v_GS_SoftwareFile|View containing collected files|
|v_GS_SoftwareProduct|View containing collected software taken from *.* files headers|
|v_GS_SoftwareUsageData|Data about files usage by users|

## Proposed Targeted Software Inventory setup

Let's suppose that we are interested to track Google Chrome daily. Into `Default Client Settings` on server set Software Inventory in following way:

![File Filters](images/21c8191db39041d69b5edd41d119082c/2019-05-28_103145.png)

* Inventory reporting detail - Product Only

This setting will reduce the network traffic during data transfer to the SCCM Server.

* Inventory these file types - *.exe

Create two *.exe filters and limit scan to the google chrome installation paths. This will reduce the load on client machine.

![File Filters](images/21c8191db39041d69b5edd41d119082c/2019-05-28_103252.png)

As we are interested only about installed products, we set the filter to *.exe only files.
Normally chrome default installation paths are:

on 64 bit OS

``` cmd
C:\Program Files (x86)\Google\Chrome  
```

on 32 bit OS

``` cmd
C:\Program Files\Google\Chrome
```

![Scan Paths](images/21c8191db39041d69b5edd41d119082c/2019-05-28_103406.png)

* Configure the display names for manufacturer or product - Not really necessary but could help to make order into your resulting view

![Product DisplayName Config](images/21c8191db39041d69b5edd41d119082c/2019-05-28_103604.png)

## Retrive software scan results

### Basic query syntax

``` sql
SELECT
    [ResourceID]
   ,[ProductID]
   ,[CompanyName]
   ,[ProductName]
   ,[ProductVersion]
   ,[ProductLanguage]
  FROM [v_GS_SoftwareProduct]
  WHERE [ProductName] = 'Google Chrome'
```

Result will be like this:

![Basic query result](images/21c8191db39041d69b5edd41d119082c/2019-05-28_105602.png)

### Reverse engineered view + host names detail

``` sql
SELECT DISTINCT
     rv.Name0 AS [HostName]
    ,sp.CompanyName
    ,sp.ProductName
    ,sp.ProductVersion
    ,sp.ProductLanguage
  FROM SoftwareProductMap AS sp
  INNER JOIN SoftwareInventory AS si ON sp.OldProductId = si.ProductId
  INNER JOIN v_R_System AS rv ON si.ClientId = rv.ResourceID
  WHERE sp.ProductName like 'Google%Chrome'
```

Result will be like this:

![Advanced query result](images/21c8191db39041d69b5edd41d119082c/2019-05-28_110632.png)

### Query to overview installed chrome versions

``` sql
SELECT DISTINCT
     COUNT(sp.ProductVersion),
  sp.ProductVersion
  FROM SoftwareProductMap AS sp
  INNER JOIN SoftwareInventory AS si ON sp.OldProductId = si.ProductId
  INNER JOIN v_R_System AS rv ON si.ClientId = rv.ResourceID
  WHERE sp.ProductName like 'Google%Chrome'
  GROUP BY sp.ProductVersion
```

Result will be like this:

![Count query result](images/21c8191db39041d69b5edd41d119082c/2019-05-28_132500.png)

## Pros & Cons of both methods

Each method is valid, depends of your requirements and circumstances. Let's see Pros & Cons according to my personal opinion.

## Hardware Inventory

|Pros|Cons|
|---|---|
|Fast, as scans registry keys|Less accurate, as registry values could be faked|
|Delta data upload support|Loads CPU, as performing full Hardware Inventory scan, not possible to scan only for installed software|

## Software Inventory

|Pros|Cons|
|---|---|
|More accurate results, as *.exe header description is more difficult to fake, instead of registry key|Specific configuration required|
|Best for very specific and frequent Inventory Cycles|Slower in case of wrong setup|
|Delta data upload support||
|Scheduled and runs separatelly from Hardware Inventory Cycle||