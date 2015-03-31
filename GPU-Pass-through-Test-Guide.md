This is a set of instructions to help get useful coherent data out of GPU pass-through testing. The main idea here is to note **EVERYTHING** about the test when it is done.

### Pass-through Setup Instructions

First these are the steps to setup VMs for GPU pass-through. The outdated OpenXT documentation covers this but it is no longer correct.

TODO JED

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