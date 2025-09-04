# Magisk Delta (Kitsune) System Mode Installation Scripts

These scripts are used to install Magisk Delta System Mode version in Android emulators.

## File Description

- `install_magisk_to_emulator.bat` - Windows batch script for automated installation process
- `install_system.sh` - Android Shell script for executing system mode installation
- `Kitsune-Mask-debug-27.0/` - Extracted Magisk Delta directory (required)

## Features

### install_magisk_to_emulator.bat
├── Environment Check & Device Connection
│   ├── ADB connection status detection
│   ├── Device platform information retrieval
│   └── ROOT status pre-check
├── File Preparation & Permission Acquisition  
│   ├── Directory validation
│   ├── File pushing to device
│   └── Working directory creation
├── File Transfer to Android Device
│   ├── Assets extraction
│   ├── Architecture-specific library handling
│   └── Permission setting
└── Call install_system.sh
    ├── System partition handling
    ├── Magisk core installation
    ├── Boot script configuration
    ├── Data environment establishment
    └── Integrity verification

### install_system.sh
Based on the `direct_install_system` function from `manager.sh` in Magisk Delta source code:

1. **System Partition Handling**
   - Remount system partition as read-write
   - Create tmpfs mirror for safe operations
   - Handle different system architectures (rootfs/system-as-root)

2. **Magisk Core Installation**
   - Copy binary files to `/system/etc/init/magisk/`
   - Select appropriate magisk version based on device architecture (32-bit/64-bit)
   - Set correct SELinux context and permissions

3. **Boot Script Configuration**
   - Check kernel SELinux dynamic policy support
   - Patch SELinux policy files (if needed)
   - Add init boot scripts to system

4. **Data Environment Establishment**
   - Create Magisk configuration files
   - Set system mode identifier

5. **Integrity Verification**
   - Verify successful file writing
   - Clean up temporary files
   - Provide installation status feedback

## Usage

1. Ensure emulator is running with developer options and USB debugging enabled
2. Place extracted `Kitsune-Mask-debug-27.0/` directory in the same folder as scripts
3. Run `install_magisk_to_emulator.bat` as administrator
4. Follow the prompts to complete installation
5. Reboot device after installation

## Installation Process Log Example

```
- Device platform: x86_64

- Installing: R65C33E4F-kitsune (27001)

****************************

Magisk Delta (System Mode)

by HuskyDG

****************************

*******************

Powered by Magisk

*******************

umount: can't unmount /proc/4385/attr: Invalid argument

- Remount system partition as read-write

- Cleaning up enviroment...

20000+0 records in
20000+0 records out
20480000 bytes (19.5MB) copied, 0.023374 seconds, 835.6MB/s

- Copy files to system partition

- Check if kernel supports dynamic SELinux Policy patch

- Add init boot script

[*] Reflash your ROM if your ROM is unable to start
and do not use this method to install Magisk

- All done!
```

## Technical Details

- **Version**: Magisk Delta R65C33E4F-kitsune (27001)
- **Installation Mode**: System Mode
- **Supported Architectures**: x86, x86_64, arm, arm64
- **API Requirements**: Android 5.0+ (API 21+)
- **Special Features**: 
  - Automatic architecture detection
  - Dynamic SELinux policy patching
  - Safe system partition operations
  - Complete error handling and rollback mechanisms

## Important Notes

1. This method directly modifies system partition, ensure you have system backup
2. If device fails to boot, please reflash ROM
3. System mode installation doesn't require boot image modification
4. Supports addon.d survival scripts for automatic reinstallation after OTA updates

## Troubleshooting

- **"! System partition is read-only"**: Device system partition is read-only, may need to root device first
- **"! Kernel does not support dynamic SELinux Policy patch"**: Kernel doesn't support dynamic SELinux policy, but installation can continue
- **"! Insufficient free space"**: Insufficient system partition space (at least 20MB required)

## Based on Source Files

- `Kitsune-Mask-debug-27.0/assets/util_functions.sh`
- `Kitsune-Mask-debug-27.0/res/raw/manager.sh`
- `Kitsune-Mask-debug-27.0/assets/addon.d.sh`
- `Kitsune-Mask-debug-27.0/assets/uninstaller.sh`
