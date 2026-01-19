# Dasharo sample task

## Overview

You will make the existing `Fast Boot` feature configurable at build time by
adding coreboot Kconfig options and exposing them to the EDK2 build system
through
[PCDs](https://tianocore-docs.github.io/edk2-DecSpecification/release-1.27/2_dec_file_overview/210_pcd_usage.html).

`Fast Boot` and `Quiet Boot` features have been introduced in
[the following edk2 PR](https://github.com/Dasharo/edk2/pull/204) and
they lacked build time configuration at the time (have been always enabled).

**Time limit**: 90 - 120 minutes maximum (?)

**Goal**: We want to observe your ability to work with complex,
multi-repository codebases and heterogeneous build systems. This task involves
understanding the integration between coreboot (using Kconfig and GNU Make) and
EDK2 (using its own build system and PCDs), navigating unfamiliar code, and
applying patterns you discover to implement a practical feature.

## Background

Our firmware stack consists of:
- **coreboot**: Hardware initialization, uses Kconfig for build configuration
  - [use 617634ff revision as a base](https://github.com/Dasharo/coreboot/tree/617634ffa5e32b64e8cfd0b91eb09e65d822e3b9)
- **EDK2**: UEFI payload implementation, uses PCDs (Platform Configuration
Database) for build configuration
  - [use 5556f919 revision as a base](https://github.com/Dasharo/edk2/tree/5556f91962b93ebf29e5cb91529195e232a322a2)

Integration:
  - EDK2 is automatically cloned and checked out based on settings in
  [platform config](https://github.com/Dasharo/coreboot/blob/617634ffa5e32b64e8cfd0b91eb09e65d822e3b9/configs/config.emulation_qemu_x86_q35_uefi_all_menus#L17)  
  - [platform config](https://github.com/Dasharo/coreboot/blob/617634ffa5e32b64e8cfd0b91eb09e65d822e3b9/configs/config.emulation_qemu_x86_q35_uefi_all_menus)
  selects certain settings to indicate which features are compiled
  - coreboot Kconfig system acts accordingly and passess build options to EDK2
  based on Kconfig settings (see for details in the `Example` section)

Building Dasharo firmware:
 - follow
 [QEMU building manual](https://docs.dasharo.com/variants/qemu_q35/building-manual/#requirements)
 and use `./build.sh qemu_full`

This is representative of real firmware work where you often need to work
across multiple projects with different build systems, each with their own
conventions and configuration mechanisms.

## Example: Network Boot feature

This example demonstrates how we can pass the information from coreboot to EDK2
to set the default state of the Network Boot feature.

1. coreboot EDK2 Dasharo Kconfig
([payloads/external/edk2/Kconfig.dasharo](https://github.com/Dasharo/coreboot/blob/617634ffa5e32b64e8cfd0b91eb09e65d822e3b9/payloads/external/edk2/Kconfig.dasharo#L200))

```kconfig
config EDK2_DASHARO_NETWORK_BOOT_DEFAULT_ENABLE
	bool "Enable EDK2 network boot option by default"
	default n
	help
	  Enables the network boot option in EDK2 by default.
```

2. coreboot EDK2 Makefile - convert to PCD
([payloads/external/edk2/Makefile](https://github.com/Dasharo/coreboot/blob/617634ffa5e32b64e8cfd0b91eb09e65d822e3b9/payloads/external/edk2/Makefile#L368))


```makefile
# DASHARO_NETWORK_BOOT_DEFAULT_ENABLE   = FALSE
ifeq ($(CONFIG_EDK2_DASHARO_NETWORK_BOOT_DEFAULT_ENABLE),y)
BUILD_STR += --pcd gDasharoSystemFeaturesTokenSpaceGuid.PcdDefaultNetworkBootEnable=TRUE
endif
```

3. coreboot Makefile pass-through
([payloads/external/Makefile.mk](https://github.com/Dasharo/coreboot/blob/617634ffa5e32b64e8cfd0b91eb09e65d822e3b9/payloads/external/Makefile.mk#L225))

```makefile
CONFIG_EDK2_DASHARO_NETWORK_BOOT_DEFAULT_ENABLE=$(CONFIG_EDK2_DASHARO_NETWORK_BOOT_DEFAULT_ENABLE) \
```

4. EDK2 PCD declaration
([DasharoModulePkg/DasharoModulePkg.dec](https://github.com/Dasharo/edk2/blob/5556f91962b93ebf29e5cb91529195e232a322a2/DasharoModulePkg/DasharoModulePkg.dec#L51))

```
[PcdsFixedAtBuild]
  [...]
  gDasharoSystemFeaturesTokenSpaceGuid.PcdDefaultNetworkBootEnable|FALSE|BOOLEAN|0x00000009
```

5. EDK2 module INF
([DasharoModulePkg/DasharoBootPolicies/DasharoBootPolicies.inf](https://github.com/Dasharo/edk2/blob/5556f91962b93ebf29e5cb91529195e232a322a2/DasharoModulePkg/DasharoBootPolicies/DasharoBootPolicies.inf#L52))
```
[Pcd]
  gDasharoSystemFeaturesTokenSpaceGuid.PcdDefaultNetworkBootEnable
```

6. EDK2 Dasharo variable definition
([DasharoModulePkg/Include/DasharoOptions.h](https://github.com/Dasharo/edk2/blob/5556f91962b93ebf29e5cb91529195e232a322a2/DasharoModulePkg/Include/DasharoOptions.h#L29))

> This is EFI variable name storing Network Boot status.

```c
#define DASHARO_VAR_NETWORK_BOOT                  L"NetworkBoot"
```

7. EDK2 C code
([DasharoModulePkg/DasharoBootPolicies/BootPolicies.c](https://github.com/Dasharo/edk2/blob/5556f91962b93ebf29e5cb91529195e232a322a2/DasharoModulePkg/DasharoBootPolicies/BootPolicies.c#L63)):

```c
#include <Library/PcdLib.h>

[...]

  Status = GetVariable2 (
             DASHARO_VAR_NETWORK_BOOT,
             &gDasharoSystemFeaturesGuid,
             (VOID **) &EfiVar,
             &VarSize
             );

  if (Status == EFI_NOT_FOUND)
    mNetworkBootPolicy.NetworkBootEnabled = FixedPcdGetBool(PcdDefaultNetworkBootEnable);
  else if ((Status != EFI_NOT_FOUND) && (VarSize == sizeof(*EfiVar)))
    mNetworkBootPolicy.NetworkBootEnabled = *EfiVar;
```

## Additional references

* [coreboot Kconfig](https://doc.coreboot.org/getting_started/kconfig.html)
* [Building Dasharo for QEMU](https://docs.dasharo.com/variants/qemu_q35/building-manual/)
* [EDK II documentation](https://tianocore-docs.github.io/)

## Your task

Make the `Fast Boot` feature **build time configurable** so it can be:
- Enabled/disabled via coreboot Kconfig
- Conditionally compiled in EDK2 based on Kconfig settings
- Excluded from the binary when not needed (reduces payload size)

Study the `Network Boot` example provided below to understand the integration flow:

```
coreboot config -> Kconfig option -> Makefile -> --pcd parameter -> EDK2 PCD declaration -> C code conditional
```

Bonus points:
- Make the feautre also runtime confgurable by exposing option in the firmware
UI by following
[this documentation](https://github.com/Dasharo/edk2/blob/dasharo/DasharoModulePkg/Documentation/AddNewSetting.md)

Task delivery:
- submit coreboot PR targetting [test_base branch](https://github.com/Dasharo/coreboot/tree/test_base)
- submit edk2 PR targetting [test_base branch](https://github.com/Dasharo/edk2/tree/test_base)
