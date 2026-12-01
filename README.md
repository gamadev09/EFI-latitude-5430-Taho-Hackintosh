# Dell Latitude OpenCore EFI

OpenCore EFI configuration tested on **macOS Tahoe 26.7.3** (`MacBookPro16,2` SMBIOS).

## Screenshot

![macOS Tahoe 26.7.3](screenshot.png)

> **Note:** Add your `screenshot.png` file to this directory (or update the filename above).

## Status

- **macOS Version:** macOS Tahoe 26.7.3
- **What Works:** Everything (Wi-Fi, Bluetooth, Audio, HDMI, Trackpad, Brightness, Battery, Sleep/Wake, USB, iServices, AirDrop, Airplay, etc.)
- **What Doesn't Work:** None

## Before You Use

Sensitive SMBIOS values (`MLB`, `ROM`, `SystemSerialNumber`, and `SystemUUID`) have been removed from `oc/config.plist`.

Before booting:
1. Generate your own SMBIOS for **`MacBookPro16,2`** (e.g., using [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)).
2. Fill in `PlatformInfo -> Generic` (`MLB`, `ROM`, `SystemSerialNumber`, `SystemUUID`) in `oc/config.plist`.

## Included Kexts & Drivers

- **Drivers:** `HfsPlus.efi`, `OpenCanopy.efi`, `OpenRuntime.efi`, `ResetNvramEntry.efi`
- **Core / Graphics / Audio:** `Lilu.kext`, `VirtualSMC.kext`, `WhateverGreen.kext`, `WhateverXe.kext`, `NootedGreen.kext`, `AppleALC.kext`, `SimpleHDA.kext`
- **Networking / Bluetooth:** `AirportItlwm.kext`, `itlwm.kext`, `IntelBluetoothFirmware.kext`, `IntelBTPatcher.kext`, `BlueToolFixup.kext`, `IntelMausiEthernet.kext`
- **Input / Sensors / Power:** `VoodooI2C.kext`, `VoodooI2CHID.kext`, `VoodooPS2Controller.kext`, `SMCBatteryManager.kext`, `SMCDellSensors.kext`, `SMCLightSensor.kext`, `SMCProcessor.kext`, `SMCSuperIO.kext`, `BrightnessKeys.kext`, `LatitudeBacklightFallback.kext`
- **Other:** `AMFIAnchor.kext`, `AMFIAnchorInjector.kext`, `AMFIPass.kext`, `CpuTopologyRebuild.kext`, `NVMeFix.kext`, `RestrictEvents.kext`, `Sinetek-rtsx.kext`, `USBToolBox.kext`, `UTBMap.kext`, `XHCI-unsupported.kext`
