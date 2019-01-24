The UberStrike client can be very hard to debug at times, as there is generally no way to log what goes on. Although it should be possible to attach a Unity debugger through dnSpy, some do not have success with this, and may create a debug build through the following method.

# **Prerequisites:**

You will need a clean install of UberStrike, Unity Debugging DLLs, and Unity 4.6.5f1.

UberStrike's Unity build version is 4.6.5f1. 

Download UberStrike using steam://install/291210. Copy and paste it into your browser's address bar and open it with Steam.

Download 'Unity-debugging-4.x.zip' from the dnSpy releases [here](https://github.com/0xd4d/dnSpy/releases).

Download Unity 4.6.5f1 from the Unity archive [here](https://unity3d.com/get-unity/download/archive). You don't need a license. Install it and remember the install directory.

# **Installation:**

**1.** Go to `(Unity4.6.5f1)\Editor\Data\PlaybackEngines\windowsstandalonesupport\Variations\win32_development`. Keep this window open.

**2.** Go to your UberStrike directory and back it up.

**3.** Copy the 'Data' folder and 'player_win.exe' from the directory at step 1 into your UberStrike directory.

**4.** Rename player_win.exe to UberStrike.exe, and rename the Data folder to UberStrike_Data and merge the folders, overwriting everything prompted.

**5.** Congratulations! If you start up the game, you should see 'Development Build' in the bottom right corner, and a handy debug console in the bottom left which shows all logged errors.