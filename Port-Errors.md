Use this page if BARL shows one of these:

- **Port permission denied** (for example `EACCES: permission denied ...`)
- **Port already in use**
- **No internet connection**, while your internet works fine
- BARL stays stuck on **Connecting to the BARL application**

**Why it happens:** another program (or Windows itself) has taken the port BARL uses to talk to your overlay. The fix below gives it back to BARL.

> 💡 If BARL shows a green **Possible Fix** button, try that first.

## Quick fix (temporary)

Works right away, but the problem can come back later. If it does, see [Keeps coming back?](#keeps-coming-back) below.

1. Close BARL.
2. Open Windows search, type **Command Prompt**, right-click it and choose **Run as administrator**.
   ⚠️ Don't skip this, the commands don't work without admin rights.
3. Run:
   ```
   net stop winnat
   ```
4. Then run:
   ```
   net start winnat
   ```
5. Start BARL right away.

## Keeps coming back?

If you need the quick fix again and again, there's a permanent fix. Ask for it in **#general-help** on the [BARL Discord](https://discord.gg/GtMVHa2JbP).

## Still not working?

- **School, work or public network?** That network's firewall can block BARL. Try on your own network.
- Make sure your antivirus or a VPN app isn't blocking BARL. If Windows asks, allow BARL through the firewall.
- Still stuck? Ask in **#general-help** on the [BARL Discord](https://discord.gg/GtMVHa2JbP).
