# Error 21/22: Communication Blocked

If you encounter this error, follow these steps to resolve it:

1. Close BARL
2. Open **Windows Search**.  
3. Type **"Command Prompt"**.  
4. Right-click and select **"Run as administrator"**.  
5. Type and run:  
```net stop winnat```
6. Type and run:  
```net start winnat```
7. Launch **BARL** as soon as possible after running these commands.  

If done correctly, you should see the following confirmation: 

![image](https://github.com/user-attachments/assets/4d99e4d5-9a5c-4a85-9461-aee2698f26f7)


Following these steps should fix the issue. If the problem persists, contact support in the [Discord](https://discord.gg/GtMVHa2JbP).
