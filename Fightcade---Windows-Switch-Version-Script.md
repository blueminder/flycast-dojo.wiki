To make switching versions simpler, I made this script to automatically back up your old version, install the new version, and copy over your old files (including controller mappings, ROMs, and BIOS files).

Once you're set up, you can launch this script every time you want to switch between versions without having to manually rename folders yourself.

1. Download the zip file for the latest Flycast Dojo release here (listed under **Assets**): https://github.com/blueminder/flycast-dojo/releases
2. Download [SwitchFlycast.bat](https://flycast.dojo.ooo/SwitchFlycast.bat).
3. Place both `SwitchFlycast.bat` and `flycast-dojo-<version>.zip` into your `Fightcade\emulator` folder.

![image](https://user-images.githubusercontent.com/504581/232937672-31e54443-1ab6-4d94-b405-2a40c1ab0d05.png)

4. Open the folder in Windows Explorer and double click `SwitchFlycast.bat`. After you follow the prompts, you should be all set up with your new version of Flycast Dojo, along with all of your old files copied over.

![image](https://user-images.githubusercontent.com/504581/232937741-e6ade80c-78af-4675-8cec-c76c56bb833a.png)

5. To switch between versions, just double click `SwitchFlycast.bat` again. This will switch between versions seamlessly.

![image](https://user-images.githubusercontent.com/504581/232937764-1e3ac5f8-4687-4e8d-98bb-feef2d47f6e8.png)

No files are removed in this process, so you will still have your old files intact in the `flycast_previous` folder.

If you ever want to revert to your old setup, just delete the folder containing the version you wish to remove, and make sure the folder you want to keep is named `flycast`.