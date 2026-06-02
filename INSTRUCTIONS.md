###### **Phase 1: Flash TWRP Recovery (Using A PC)**

1. Power of the tablet completely.
2. Boot into Download Mode: Press and hold the Power + Home + Volume Down buttons at the same time. When the warning screen appears, press Volume Up to proceed.
3. Extract Odin.zip to your PC.
4. Open Odin on the PC and connect the tablet using a USB cable. One of the ID:COM boxes in Odin should turn blue or green, confirming a successful connection.
5. Click the AP button in Odin, browse your computer files, and select **TWRPgtanotexlwifi.tar.**
6. Click on the Options tab on the left side of Odin and uncheck "Auto Reboot".
7. Click Start. When the process finishes successfully, Odin will display a green "PASS" message.

###### **Phase 2: Boot Into TWRP And Format Data**

1. Unplug the USB cable from the tablet.
2. Force the tablet to restart by holding down Power + Home + Volume Down until the screen turns completely black.
3. Immediately release the Volume Down button and hold the Volume Up button instead (while keeping Power + Home held down).
4. Release all buttons as soon as the TWRP team screen appears.
5. Once inside the TWRP interface, swipe the slider at the bottom to allow system modifications.
6. Tap Wipe, then tap Format Data. Type yes and press the blue checkmark button.
7. Return to the main menu of TWRP, tap Reboot, and select Recovery. The tablet will restart back into the TWRP interface.

###### **Phase 3: Transfer And Flash The Files**

1. Connect the tablet to the PC again. The computer should recognize the tablet's internal storage as an empty folder.
2. Copy and paste these two files from the PC into the tablet's internal storage: **Lineage21.zip, and NikGappsCore.zip.**
3. On the tablet screen, tap Install.
4. Select **Lineage21.zip** and swipe the slider at the bottom to begin flashing the operating system.
5. Once the OS finishes installing, return to the Install menu, select **NikGappsCore.zip**, and swipe to flash it. This package installs the framework required for Google apps.



###### **Phase 4: Final Reboot**

1. After both files are successfully flashed, tap the Wipe Cache/Dalvik button.
2. Tap Reboot System.

The first boot sequence into Android 14 typically takes between 3 to 7 minutes while the system configures itself. Once complete, the tablet will load directly into the initial setup wizard.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_





##### **Credits:**



* Thanks to K9100ii for providing the LineageOS 21 ZIP, and the TWRP .tar file.

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_



PS: This kit will ONLY work on the SM-P580, or gtanotexlwifi.

