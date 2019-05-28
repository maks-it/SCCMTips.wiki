Let's suppose that we need to have refreshed data about some critical for your enterprise software daily. How is it possible to achieve?

Know and suggested solutions around the internet is to schedule daily Hardware Inventory cycle and disable Software Inventory as according to them it's useless. I'm not agree and in this tutorial I try to explain why.


|SQL View|Description|
|---|---|
|v_GS_SoftwareProduct|View containing collected software taken from *.exe files headers|


```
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


```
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



