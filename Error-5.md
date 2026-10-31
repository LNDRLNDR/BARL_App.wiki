> ⚠️ **Legacy page.** This is for BARL 1.x, which used BakkesMod. BARL 2.0 and newer doesn't need BakkesMod. Having trouble with the current version? Start at the [Home](Home) page.

# Error 5: Issue with "RCON Allowed Commands List"

If you encounter this error, follow these steps to resolve it:

1. Open your BakkesMod folder by launching the BakkesMod **Launcher**, clicking the **"File"** menu, and selecting **"Open BakkesMod folder"**.  
2. Navigate to the **`data`** folder inside the BakkesMod directory.  
3. Right-click **`rcon_commands.cfg`** inside the **`data`** folder and open it with a text editor (e.g., Notepad).  
4. Ensure the file contains at least the following commands (or replace its contents with the following):  
```
ws_inventory
sendback
rcon_password
plugin
cl_settings_refreshplugins
rcon_refresh_allowed
cl_rendering_scaleform_disabled
replay_gui
```
5. Save the file.  
6. Restart **BARL** and check if the issue is fixed.  


Following these steps should fix the issue. If the problem persists, contact support in the [Discord](https://discord.gg/GtMVHa2JbP).