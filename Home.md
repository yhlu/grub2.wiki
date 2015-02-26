<p>Welcome to the grub2 x86 load high extension wiki!</p>

<p>Extend linux/initrd command to load v3.9 above kernel initrd above 4G.</p>

<p>Need to use loadmemmax in grub.cfg to enable it, otherwise kernel/initrd
will still be loaded under 4G.</p>

<p>sample grub.cfg</p>

<p>menuentry "testlinux 64bit entry serial" {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;loadmemmax 0x1ffffffff<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;linux /linux ramdisk_size=262144 root=/dev/ram0 rw ip=dhcp console=uart8250,io,0x3f8,115200n8<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;initrd /initrd.img<br>
}</p>

<p>menuentry "testlinux 64bit entry serial efi" {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;loadmemmaxefi 0x1ffffffff<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;linuxefi /linux ramdisk_size=262144 root=/dev/ram0 rw ip=dhcp console=uart8250,io,0x3f8,115200n8<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;initrdefi /initrd.img<br>
}</p>
