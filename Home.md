# OneSwap

oneswap aims to provide a smooth VM migration path from vCenter to OpenNebula KVM


### Prerequisites:
- virt-v2v
- libguestfs-tools
- nbdkit 
- nbdkit-plugin-dev 
- nbdkit-plugin-libvirt
- libguestfs-xfs ( for XFS guests )
- libguestfs-zfs ( for ZFS guests )

### Optional requirements:
- vddk library
  * VDDK library is not freely distributable and you can download it from VMWare's Developers Portal
- RHSrvAny.exe - for Windows Context Injection
  * https://github.com/rwmjones/rhsrvany 