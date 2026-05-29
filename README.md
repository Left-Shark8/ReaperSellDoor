# ReaperSellDoor

Drag-and-drop SellDoor package customized for Reaper.

## Install

Copy these folders into your server's Rocket folder:

```text
Rocket/
  Plugins/
    SellDoor.dll
  Libraries/
    0Harmony.dll
```

Restart the server after replacing the files.

## Sign Format

Owned property signs/placards are refreshed to:

```text
Owner: Sharky
Last seen: 5/29/26
```

The plugin stores last-seen data in:

```text
LastSeen.<MapName>.json
```

Existing saved doors/signs are refreshed on plugin load. You can also refresh them manually.

## Commands

```text
/selldoor <price>
/costdoor
/buydoor
/checkdoor
/deletedoor
/linkdoor <id>
/unlinkdoor
/refreshdoorsigns
```

## Permissions

```xml
<Permission Cooldown="0">selldoor</Permission>
<Permission Cooldown="0">costdoor</Permission>
<Permission Cooldown="0">buydoor</Permission>
<Permission Cooldown="0">selldoor.admin</Permission>
<Permission Cooldown="0">checkdoor</Permission>
<Permission Cooldown="0">deletedoor</Permission>
<Permission Cooldown="0">linkdoor</Permission>
<Permission Cooldown="0">unlinkdoor</Permission>
<Permission Cooldown="0">refreshdoorsigns</Permission>
```

## Config

Date format is configurable:

```xml
<LastSeenDateFormat>M/d/yy</LastSeenDateFormat>
```
