# Intro

These steps that are applicable to all versions of ConfigMgr. The only possible difference that some of the file locations may be changed between versions.

## How to Troubleshoot ConfigMgr Inventory Issues

### Phase 1 – Client PC

When troubleshooting a client PC, the `InventoryAgent.log` will never say what is happening to the Hardware Inventory Cycle or Software Inventory Cycle and etc. It will only list the Globally Unique Identifier (GUID) which is associated to the action. This table provides you some detail about GUID link to Inventory Actions.

|Num|GUID|Description|
|---|---|---|
|1|{00000000-0000-0000-0000-000000000001}|Hardware Inventory - (ConfigMgr Control Panel Applet - Hardware Inventory Cycle)|
|2|{00000000-0000-0000-0000-000000000002}|Software Inventory - (ConfigMgr Control Panel Applet - Software Inventory Cycle)|
|3|{00000000-0000-0000-0000-000000000003}|Discovery Inventory - (ConfigMgr Control Panel Applet - Discovery Data |Collection Cycle)
|4|{00000000-0000-0000-0000-000000000010}|File Collection - (ConfigMgr Control Panel Applet - File Collection Cycle)|

In case you want to see the [Full List](SCCM-Client-Actions).

Here we take Hardware Inventory as an example, but if you need to troubleshoot any other inventory type, the process is exactly the same.

Simply replace the Hardware Inventory GUID with its GUID ID.

Open the Control Panel and select the ConfigMgr applet. Select the Actions tab. Select Hardware Inventory Cycle, and then click Run Now.

![Phase-1-Actions-Tab](images/4ebe9b97ecd94077a977847dfcbc3163/Phase-1-Actions-Tab.png)

Click OK twice, to close the ConfigMgr applet.

![Phase-1-Close-ConfigMgr-Applet](images/4ebe9b97ecd94077a977847dfcbc3163/Phase-1-Close-ConfigMgr-Applet.png)

Next, open the `InventoryAgent.log` using `CMTrace`. Confirm that the hardware inventory has started by locating the GUID. Notice that this inventory cycle is a Delta inventory cycle.

![Phase-1-InventoryAgentLog](images/4ebe9b97ecd94077a977847dfcbc3163/Phase-1-InventoryAgentLog.png)

Wait for the inventory to complete. **NEW** Note the GUID. Microsoft mixing and matching GUIDs within a task. The GUID is not the same GUID used to identify the hardware inventory task.

![Phase-1-Inventory-Cycle-Completed](images/4ebe9b97ecd94077a977847dfcbc3163/Phase-1-Inventory-Cycle-Completed.png)

Now, open the `CcmMessaging.log` using `CMTrace`. Search for the GUID noted in the previous step. Then look for the message that says, "MESSAGE PAYLOAD TRANSFER COMPLETE". Make sure that the status message says SUCCESS. This means that the file is uploaded to your MP. If this step fails, you should look at the IIS logs (Phase 2 – MP Server) to see if there is any indication to find why it failed, such as certificate errors or something else.

![Phase-1-CcmMessagingLog](images/4ebe9b97ecd94077a977847dfcbc3163/Phase-1-CcmMessagingLog.png)

Next, on client computer with a problem, open a command prompt and record IP addresses for connected network adapter.

![Phase-1-Command-Prompt](images/4ebe9b97ecd94077a977847dfcbc3163/Phase-1-Command-Prompt.png)

## Phase 2 – MP Server

In Phase 2, locate your IIS logs on your MP server. They are generally found here: `C:\inetpub\logs\LogFiles`. Again, use `CMTrace`, open the current IIS log, and locate the IP address for the problem client PC. Notice the GUID is listed three times for the client IP address.

![Phase-2-IIS-Logs](images/4ebe9b97ecd94077a977847dfcbc3163/Phase-2-IIS-Logs.jpg)

If you get to this point then you know that the PC transferred its inventory to the MP and therefore it is not a client problem. If you don’t get the above lines with the GUID then the problem is on the client.

Now locate your MP client logs. These logs can be located in a few different places, but generally they will be either on the same drive as your ConfigMgr site server installation, something like `...\SMS_CCM\Logs` or `C:\Windows\ccm\logs` .

Open the `MP_hinv.log`, and search for the computer name. The row where you find it is marked by red arrow. In the screenshot, you can see that the hardware inventory from my client was received by the MP and moved into MP outboxes. Make a note of the file name.

![Phase-2-MP_hinvLog](images/4ebe9b97ecd94077a977847dfcbc3163/Phase-2-MP_hinvLog_0.png)

At this point you know that you don’t have a problem with the MP.

## Phase 3 – Site Server

Now move to your ConfigMgr site server. Open up the `dataldr.log` located here `...\Logs`. Notice that the file is moved from the `dataldr.bo`x to the `authenticated dataldr.box.`

![Phase-3-dataldrLog_1](images/4ebe9b97ecd94077a977847dfcbc3163/Phase-3-dataldrLog_1.png)

Then notice a few lines later that the PC name is listed (green arrow) and the inventory is being added to the ConfigMgr 2012 database. You can see that it is added into the ConfigMgr 2012 database because `(267 stored procs in XH7WJNQFT.MIF)` were executed within the database.

This also means that ~267 items were updated on the client PC from the last time the hardware inventory was run. For a full inventory expect the number of executed stored procedures to be well over 3,000.

![Phase-3-dataldrLog_1](images/4ebe9b97ecd94077a977847dfcbc3163/Phase-3-dataldrLog_2.png)

To confirm that the data is updated and added to the ConfigMgr 2012 database, open Resource Explorer

``` sql
select * from SMS_R_System where Name0='Your computer name'
```

![Phase-3-Resource-Explorer](images/4ebe9b97ecd94077a977847dfcbc3163/Phase-3-Resource-Explorer_1.png)

Under Hardware Inventory select Workstation Status, review the last hardware scan date. This date/time will match the date/time for the hardware inventory as seen in the `InventoryAgent.log`. Watch out for Time Zone Offset if the time doesn’t exactly match.

![Phase-3-Resource-Explorer](images/4ebe9b97ecd94077a977847dfcbc3163/Phase-3-Resource-Explorer_2.png)

## Conclusions

By following the steps outlined within this blog post you can effectively troubleshoot ConfigMgr hardware inventory issues within the ConfigMgr console.
