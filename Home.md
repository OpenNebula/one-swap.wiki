![OneSwap Logo Color](https://github.com/OpenNebula/one-swap/assets/92747003/a770a3e2-2774-4682-ab36-c18d6e75f442)


OneSwap aims to provide a smooth VM migration path from vCenter to OpenNebula KVM using the command line.  OneSwap should be ran directly from the OpenNebula frontend as it will automatically create the resources for your virtual machine. There are two main conversions modes: virt-v2v, and qemu-img conversion.  The default mode is generally virt-v2v and is recommended for Windows VMs, however there is a fallback method using qemu-img which can help with Linux distributions that cannot be converted using virt-v2v.

Please make sure you read through the Requirements page thoroughly, and we highly recommend you followed the extra actions which will improve guest compatibility for conversions.


## Contents
1. [Requirements](https://github.com/OpenNebula/one-swap/wiki/1.-Requirements)
2. [Workload Preparation](https://github.com/OpenNebula/one-swap/wiki/2.-Workload-Preparation)
3. [Usage and Limitations](https://github.com/OpenNebula/one-swap/wiki/3.-Usage-and-Limitation)
4. [Parameters](https://github.com/OpenNebula/one-swap/wiki/4.-Parameters)