# Project Ghostlink setup and first use

This guide follows the current Windows x64 release. It covers PS3MAPI setup, connecting to Destiny, and the main Ghostlink features.

## Requirements

- A Windows x64 PC.
- A PS3 running Destiny 1 on CFW or HEN.
- [webMAN MOD](https://github.com/aldostools/webMAN-MOD) installed, with PS3MAPI enabled.
- The PC and PS3 connected to the same local network.

## Download and launch Ghostlink

1. Download the latest Windows x64 build from the [Releases page](../../releases).
2. Extract the entire ZIP archive to a folder. Keep `GhostlinkCtl.exe` and the `data` folder beside `Project-Ghostlink.exe`.
3. Launch `Project-Ghostlink.exe`.

## Enable PS3MAPI

1. Install [webMAN MOD](https://github.com/aldostools/webMAN-MOD) on the PS3, if needed.
2. From the XMB, open webMAN's settings.
3. Enable **PS3MAPI**.
4. Find the PS3's local IPv4 address in its network information or webMAN settings. You will enter this address in Ghostlink.

## Connect Ghostlink to Destiny

1. Start Destiny on the PS3 and leave the game running.
2. In **Settings / Connection**, choose **PS3MAPI** as the memory service.
3. Open **Home / Connection**. In **Console target**, enter the PS3's local IPv4 address.
4. Select **Connect** (or press Enter in the address field).
5. Wait for Home to report a connected state and finish any connection or executor setup before opening a feature. Ghostlink finds Destiny's process through PS3MAPI after the game is running.

Use the retail or Debug `EBOOT.BIN` when connecting with Ghostlink. An edited EBOOT may be refused and prevent the connection.

If Home reports **reconnecting**, **recovering**, or **waiting for Orbit**, follow the status message and wait for the operation to settle. Some actions require Destiny to be in Orbit. Avoid repeating a memory action while Ghostlink reports that the console is temporarily unavailable; its result may be stale or uncertain.

## Use the main features

- **Character Editor:** choose gear, adjust its options, and select **Apply**.
- **Simple Mods:** toggle the mod you want.
- **Activity Loader:** choose an activity and follow the prompts.
- **Loot Drops:** choose a drop and select **Call**.
- **Teleport:** save a location or return to the last known location.
- **Item Catalog:** search for gear and filter the results.

Some actions require a specific game state, such as Orbit. The **Advanced** workspace is hidden by default; enable it in **Settings** if needed.

## Diagnose connection problems

Open **Connection Diagnostics** from the Home / Connection area to inspect network and service checks. If Ghostlink cannot connect:

1. Confirm the PS3 and PC are on the same local network.
2. Recheck the PS3's local IP address and update **Console target** if it changed.
3. Confirm PS3MAPI is enabled in webMAN MOD.
4. Make sure Destiny is running on the PS3, then connect again.
5. Follow any diagnostic result in Ghostlink. Network checks and Destiny process checks are separate steps.

If the connection drops, wait for Ghostlink's recovery or reconnect status before retrying an action. Select **Disconnect** in Home / Connection when you are finished.

## Online play

Before going online with CFW or HEN, understand the risk of a console ban and take appropriate precautions.
