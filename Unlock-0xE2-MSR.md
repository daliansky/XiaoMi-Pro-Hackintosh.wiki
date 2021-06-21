## Introduction
According to [AptioFixPkg's README](https://github.com/acidanthera/AptioFixPkg#verifymsre2), "[c]ertain firmwares fail to properly initialize 0xE2 MSR register (MSR_BROADWELL_PKG_CST_CONFIG_CONTROL) across all the cores....

CFG Lock option is available on most APTIO V firmware, although it may be hidden from the GUI. If VerifyMsrE2 reports that your 0xE2 register is consistently locked, you may try to unlock this option directly."


## How to Unlock

**TM1701:** [Cyb](http://4pda.ru/forum/index.php?showuser=914121) and [FallenChromium](https://github.com/FallenChromium) created script to unlock. Please download [DVMT_and_0xE2_fix](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/tree/main/BIOS/TM1701/DVMT_and_0xE2_fix) and read [README](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/tree/main/BIOS/TM1701/DVMT_and_0xE2_fix/README.md) to unlock.

**TM1707:** Use the [configuration table](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/tree/main/BIOS#how-to-unlock-better-performance-1) with `RU.efi` to unlock CFG LOCK.

**TM1905:** Use the [configuration table](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/tree/main/BIOS#how-to-unlock-better-performance-2) with `RU.efi` to unlock CFG LOCK.

After that, you should disable MSR 0xE2 patches.
-  For Clover users, change the following code to disable MSR 0xE2 patch:
```diff
    <key>KernelPm</key>
-   <true/>
+   <false/>
```
-  For OC users, change the following code to disable MSR 0xE2 patch:
```diff
    <key>AppleXcpmCfgLock</key>
-   <true/>
+   <false/>
```


## Credits
- [Acidanthera](https://github.com/acidanthera)
  - ~[AptioFixPkg](https://github.com/acidanthera/AptioFixPkg)~
  - [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
- [Cyb](http://4pda.ru/forum/index.php?showuser=914121), [FallenChromium](https://github.com/FallenChromium), and [goodyttoor](https://github.com/goodyttoor) for efforts on 8th Gen model
- [htmambo](https://github.com/htmambo) for efforts on 10th Gen model