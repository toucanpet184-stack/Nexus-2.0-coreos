1.install qemu
2.install iso file
3.open terminal 
4.write truncate -s 1M disk.img
qemu-system-i386 -cdrom nexus.iso -drive file=disk.img,format=raw -boot d
5.enjoy :)
