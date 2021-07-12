# How to restart / reset an application?
### When you're stuck in an app that's not loading correctly

There are various cases where an app reset could be useful:
* A 404 error without the ability to use the back button
* An empty white screen
* A link that opens in the wrong app

To solve these issues, you can use the "Reset Current Application" feature by:
* Right-clicking anywhere in the app that’s problematic
* Opening the "Help" menu in the top bar


***

# How can I get a fresh start on my Station?
### Erase one specific folder & you'll reset your Station

If you need to sign-in with a different e-mail or simply want to reset your Station, just follow this simple procedure. We'll eventually make this more intuitive but for now here are the steps you need to follow.

**Mac OS**
1. Close your Station (make sure it's completely closed, right click -> quit)
2. Open your Terminal
3. Enter the following command: rm -rf ~/Library/Application\ Support/Station 
4. Press Enter

If you want to access the folder via Spotlight, just copy/paste this: ~/Library/Application Support/Station 

**Windows**
1. Close your Station
2. In windows search bar find & open the %appdata% folder:
3. Delete the Station folder

You will have to sign-in with your e-mail again and re-install your apps.

**Linux**
1. Close your Station
2. Open a terminal 
3. Enter the following command : rm -rf ~/.config/Station 

***

# Why does copy-pasting does not always work in Station?
### It's a known bug, but there's a workaround.

On rare occasions, keyboard shortcuts for copy/paste won't work in Station.
We are currently investigating the case and we'll soon find a permanent solution.

In the meantime, use your mouse to copy/paste instead of keyboard shortcuts to correct the issue: 
1. Select and right-click on what you want to copy
2. Click "copy" in the contextual menu
3. Paste with your regular keyboard shortcuts (CMD+V or CTRL+V)

You will only have to do it once and it will work again after that.

***

# Why do links open in a blank Chrome window?
### Just restart your Google Chrome & it'll work again.

Sometimes, links opening outside of Station will trigger a blank Chrome window and you won't be able to access your content.

This a bug that is caused by Google Chrome itself that we can't do much about.
The good part is that it's really easy to fix: just restart Google Chrome and open the link again.

PS: on Mac OS, be sure to quit the application and not simply close the window

***

# Why is Station installer flagged as "dangerous" by my antivirus?
### Station is sometimes mistakenly blocked by antivirus software.

With certain antivirus and when the level of protection is set to high, Station installation file can be flagged as "dangerous" or "potentially harmful".

We guarantee that our software doesn't contain malwares or any other kind of viral threat. It's just that antivirus detection engines can sometime be too severe (or just plainly wrong) when assessing new software.

We're in the process of getting Station whitelisted by most antivirus providers, but in the meantime you can just momentarily turn off your antivirus protection to run Station setup.

***

# Why does Station installation fails on my computer?
### You either have an UnauthorizedAccessException or a 32bit system.

On Windows, there are 2 known cases where it's impossible to install Station:

**You have a 32bit system**
Station is unfortunately not compatible with 32bit systems and will never be.

**The installer crashes**
Most of the time a "System.UnauthorizedAccessException" error pops out. This is a known bug that we can't really fix but restarting your computer & running the installer a 2nd time should do the work.

If your situation doesn't fit in any of those 2 cases, just follow this procedure to send us the diagnosis files.
