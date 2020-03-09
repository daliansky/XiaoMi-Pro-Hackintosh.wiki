## Introduction
~~As we know, the Bluetooth would be invalid after a long sleep or hard restart. Because there're no driver for Intel Bluetooth in macOS, the Bluetooth hardware is not able to receive firmware from Hack. As a result, you need to warm restart from Windows to get Bluetooth run. There're three ways to get a better BT experience:~~

Thanks to [zxystd](https://github.com/zxystd) for providing [IntelBluetoothFirmware](https://github.com/zxystd/IntelBluetoothFirmware), which let the native Intel Bluetooth work. However, the current Intel BT driver can only work on macOS 10.15 and does not support some Bluetooth devices. Here are some suggestions for better BT experience: 

- ### Insert a USB Bluetooth / Disable the original one
  - Buy and insert a supported BT dongle model from [BrcmPatchRAM README](https://github.com/acidanthera/BrcmPatchRAM/tree/master/README.md)
  - Replace `/CLOVER/ACPI/patched/SSDT-USB.aml` with [SSDT-USB-USBBT.aml](https://raw.githubusercontent.com/daliansky/XiaoMi-Pro-Hackintosh/master/wiki/SSDT-USB-USBBT.aml)
    - This step is for disabling the internal Bluetooth
  - [Download](https://github.com/acidanthera/BrcmPatchRAM/releases) and add `BrcmPatchRAM3.kext`, `BrcmBluetoothInjector.kext`, and `BrcmFirmwareRepo.kext`(/L/E) or `BrcmFirmwareData.kext`(/CLOVER/kexts/Other)
  - Rebuild kextcache and restart 

- ### Solder D+ and D- wires to the WLAN_LTE slot
  - Buy and insert a supported internal wireless card(e.g. BCM943602CS) in M.2 slot
  - Carefully solder D+ and D- wires to the WLAN_LTE slot as [#7](https://github.com/stevezhengshiqi/XiaoMi-Pro/issues/7)
  - Go to Windows, run `Device Manager` to check whether the soldering is success or not
  - If success, replace `/CLOVER/ACPI/patched/SSDT-USB.aml` with [SSDT-USB-WLAN_LTEBT.aml](https://raw.githubusercontent.com/daliansky/XiaoMi-Pro-Hackintosh/master/wiki/SSDT-USB-WLAN_LTEBT.aml)

- ### Solder D+ and D- wires to the fingerprint slot
  - Buy and insert a supported internal wireless card(e.g. BCM943602CS) in M.2 slot
  - Carefully solder D+ and D- wires to the fingerprint slot as [#246](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/issues/246)
  - Go to Windows, run `Device Manager` to check whether the soldering is success or not
  - If success, replace `/CLOVER/ACPI/patched/SSDT-USB.aml` with [SSDT-USB-WLAN_LTEBT.aml](https://raw.githubusercontent.com/daliansky/XiaoMi-Pro-Hackintosh/master/wiki/SSDT-USB-FingerBT.aml)

- ### Use VM to upload Bluetooth firmware
  - Read [#262](https://github.com/daliansky/XiaoMi-Pro-Hackintosh/issues/262)