Welcome to the grub2 extension wiki!

Extend linux/initrd command to load newer kernel (3.9 above) above 4G.

Need to use loadmemmax in grub.cfg to enable it, otherwise kernel/initrd
will still be loaded under 4G.

sample grub.cfg

menuentry "testlinux 64bit entry serial" {
  loadmemmax 0x1ffffffff
  linux /linux debug ignore_loglevel initcall_debug apic=debug ramdisk_size=262144 root=/dev/ram0 rw ip=dhcp console=uart8250,io,0x3f8,115200n8 pci=realloc,pcie_bus_perf
  initrd /initrd.img
}

menuentry "testlinux 64bit entry serial efi" {
  loadmemmaxefi 0x1ffffffff
  linuxefi /linux debug ignore_loglevel initcall_debug apic=debug ramdisk_size=262144 root=/dev/ram0 rw ip=dhcp console=uart8250,io,0x3f8,115200n8 pci=realloc,pcie_bus_perf
  initrdefi /initrd.img
}
