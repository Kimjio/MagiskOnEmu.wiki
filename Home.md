## Termux
1. Run this command on Termux app to clone Magisk installer script into Termux `~/magiskonemu` directory:
```
pkg install git
git clone http://github.com/kimjio/magiskonemu
```
2. Run script:
  - **Live mode**: Run this command on Termux app to run Magisk installer script:
```
sh ~/magiskonemu/run.sh
```


## Install Zygisk Enabled Magisk on BlueStacks

> ⚠️ If you have already run BlueStacks at least once, kill `BstkSVC.exe` so that you can directly change the VM configuration file (*.bstk).

- [Video: How to install Magisk and Bluestacks emulator - Android 9](https://youtu.be/TsUE5ytJRAM)

- Recommended to install **Magisk** into **Android 9 Pie 64-bit**.

- Download lastest [BSTweaker](https://bstweaker.tk/) for debugging Bluestacks

1. You will need **BSTweaker** tool to **Unlock** the instance. The **Unlock** seems like **Unlock bootloader** on actual devices. **Unlock** the instance by **Bluestacks Tweaker** to be able to apply **Magisk** to system. If you don't **Unlock** the instance you cannot modify any thing (include `ramdisk.img`, system partition) in instance even with built-in root access from **Bluestacks**
> Or, change the root disk (`Root.vhd`) type from `Readonly` to `Normal` in the VM configuration file (*.bstk)

2. Enable **Enable root access** on *Instance settings* > *Device settings*

3. Run Magisk installer script with root access

4. Go *Install/update Magisk*

5. Select Magisk build
> ⚠️ If you select Build as *Stable*, **select version 24.3.** After version **25.0**, there is a problem that the **Manager is deleted despite the same build.**

6. Go *Install Magisk into ramdisk* > *Direct install*
- Select `/dev/block/sda1` partition in Partitions Table

5. Disable **Enable root access** on *Instance settings* > *Device settings*

6. **Reboot** the **Bluestacks** instance, enjoy **Magisk**

**IMPORTANT!! Do not Lock the instance by BSTweaker as Magisk will be wiped as well. Only do when you meet trouble with Magisk**

## Important

- To make Magisk work properly and able to hide, you will need to perform **Remove all other Root method** and your system must be writeable. For emulator, you just need to toggle off **Root** option in **Settings**.

## Update

- You can only choose one method to install Magisk, that means when you Update Magisk you must use the same method that you installed Magisk with.  Do not use multiple methods to install Magisk.
- Since Android Emulator and Android x86 usually will not have `boot.img`, you cannot update it through Magisk app directly. Use **Magisk Terminal** app to update Magisk.

## Uninstall

You can remove magisk from ramdisk or system through **Uninstall Magisk** option of this script.
