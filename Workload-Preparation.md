# Workload Preparation

### Linux Guests should have the following installed:
- Kernel Headers (kernel-devel)
- VM must be shut down cleanly from inside the guest (hibernation or suspend mode are not supported)
- Verify BIOS/UEFI firmware usage on guest
  * If UEFI boot is enabled, OpenNebula template->OS&CPU->Boot section should be configured as follows:
    * CPU architecture: x86_64
    * Machine type: q35
    * UEFI firmware: UEFI: `/usr/share/OVMF/OVMF_CODE.secboot.fd`
- Virtio drivers should be supported by the running Linux kernel (minimum kernel version v2.6.30)

### Windows Guests:
- Disable fast startup
- Must be shut down cleanly from inside the guest (hibernation or suspend modes are not supported)
- Verify BIOS/UEFI firmware usage on guest
  * If UEFI boot is enabled, OpenNebula template->OS&CPU->Boot section should be configured as follows:
    * CPU architecture: x86_64
    * Machine type: q35
    * UEFI firmware: UEFI: `/usr/share/OVMF/OVMF_CODE.secboot.fd`
- Virtio Storage/Network drivers will be injected automatically
- Windows Server 2016 onwards will requiere UEFI firmware to boot up correctly.