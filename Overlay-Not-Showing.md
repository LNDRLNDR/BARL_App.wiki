BARL is running, but you don't see the overlay in OBS (or your other stream software)? Go through this list.

## 1. Check the browser source

1. In OBS, add a **Browser** source.
2. Paste the overlay URL from the BARL app.
3. Set width to **1920** and height to **1080**. Leave the rest on default.
4. Make sure **Shut down source when not visible** is **off**.
5. Right-click the source → **Transform** → **Fit to screen**.

## 2. Check the source order

The BARL source must be **above** your game capture in the sources list. Otherwise the game covers it.

## 3. Be in a match

The overlay only shows during a match or replay, not in the menus, and not in training. To test, start a **private match with bots**.

## 4. Check the BARL app

- Is there a **red bar** at the bottom of BARL? Then BARL isn't connected to the game, see [Not Connecting to Rocket League](Not-Connecting-to-Rocket-League).
- Is the part you're missing turned on in the **Options** tab?

## 5. Still nothing?

- Hide and show the BARL source again (click the 👁 eye), or open its properties and click **Refresh cache of current page**.
- Update OBS to the latest version.

## Only part of the overlay shows?

Some parts only show at certain moments, see [What Shows When](What-Shows-When).

## You don't see it on your own screen while playing?

That's normal. BARL is a stream overlay: it shows in your stream software (and so on your stream), not in the game itself.

Still stuck? Ask in **#general-help** on the [BARL Discord](https://discord.gg/GtMVHa2JbP), with a screenshot of your OBS sources.
