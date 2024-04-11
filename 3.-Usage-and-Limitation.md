# Limitations

- Ubuntu/Debian based distributions

virt-v2v tool does not support Grub2 update. The following message will be shown during conversion process:

`WARNING: could not determine a way to update the configuration of Grub2`

Depending on GRUB2 boot up complexity and configuration, boot process would require to be fixed by OS recovery tools (SystemRescueCD or Ubuntu Live Recovery)

- Windows

Windows is only compatible with virt-v2v style conversion, will refuse to use `--custom` or `--fallback`.

# Usage

* Define your vCenter Options:

	`VOPTS='--vcenter 10.10.10.120 --vuser Administrator@VSPHERE.LOCAL --vpass password'`

	Optionally define ESXi Options, only required for direct ESXi transfer. Both options are required for this because the metadata of the virtual machine is still gathered through vCenter.

	`EOPTS='--esxi 10.10.10.121 --esxi_user root --esxi_pass password'`

* Listing Virtual Machines in vCenter:

	`oneswap list vms $VOPTS \[--datacenter DCName \[--cluster Cluster1\]\]`

* Converting VM's from vCenter to OpenNebula: 

	`oneswap convert 'Virtual Machine Name' $VOPTS \[\($EOPTS | --vddk /path/to/vddk-lib\)\]`

	Options (optional):

	`--vddk [path to vddk lib]`

	For faster conversion speeds, you can use VDDK VMware library by using `--vddk` option. You can use either the ESXi options `EOPTS` or the VDDK option, but not both. This also does not work with the custom conversion method.

	***Converting Network Interfaces***

	In each OpenNebula Virtual Network used for migration targets, create an attribute `VCENTER_NETWORK_MATCH` with the name of the Network in vCenter, This will automatically assign each NIC of the migrated VM to the proper network.

	`VCENTER_NETWORK_MATCH=VMware Network`

	oneswap requires a default network to be defined for the network interfaces that do not have a valid match by using `--network [network_ID]` option. Omitting the network argument will not generate any networks for the virtual machine and you will need to create them manually. For example:

	`oneswap convert 'Virtual Machine Name' $VOPTS --network 1`