**QCow2 Windows VM + VirtIO for Openstack**

* download virtio-win iso drivers (https://docs.fedoraproject.org/quick-docs/en-US/creating-windows-virtual-machines-using-virtio-drivers.html)
* mount the iso in the VM as cdrom
* copy the files in C:\Users\<User>
* convert to QCow2 using qemu-img convert 
* upload to Openstack and install manually the drivers (baloon and ethernet)
