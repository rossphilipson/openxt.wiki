This is a set of instructions to help get useful coherent data out of GPU pass-through testing. The main idea here is to note **EVERYTHING** about the test when it is done.

### Pass-through Setup Instructions

First these are the steps to setup VMs for GPU pass-through. The outdated OpenXT documentation covers this but it is no longer correct.

- Upgrade the firmware
- Install OpenXT
- Install a Windows 7 VM with tools
- Shutdown the VM
- Run lspci -qnn in a shell and find the card you want to passthrough, and check if it has an associated audio card
- If there is an associated audio card, pass it through to the VM
- In the main VM options tab, set 3D graphics to "Enabled", or to the GPU you want if you have multiple ones installed
- Start the VM (it will get an "HDX" badge, ignore that UI bug)
- Let Windows install its awful graphics driver, and once it's done disable the GPU in the device manager, then reboot the VM
- Download the drivers from the chip manufacturer (AMD/NVIDIA), and install then.
- Reboot the VM
- Disable the OpenXT graphics in the device manager to avoid annoying error messages.

### Testing Guidelines

When doing GPU pass-through testing it is important to note everything listed below:

* Computer/System
 * Vendor/Model
 * Form factor
 * BIOS/Firmware version
 * CPU information
 * RAM information
 * TXT/TPM enabled/disabled
 * Other custom configuration
* Guest VM
 * Windows version (+32b/64b)
 * Windows update status (installed/current)
 * Number vCPUs
 * Assigned RAM
 * Anti-virus or related software installed
 * Other software (optional)
* GPU (for 1 or more pass-through cards)
 * Vendor/Model
 * Windows driver package version
 * Card manufacturer (optional)
* OpenXT
 * Build number/Build source
 * XSM enabled/disabled
 * SELinux enabled/disabled
 * Stubdom enable/disabled
 * Other custom configuration
* Custom Build (e.g. Xen, dom0, qemu etc)
 * Version
 * Changes to module/package