# How to send patch
* Create patch or patches `git format-patch HEAD^`
* Send the patch
```
git send-email --smtp-server=smtp.intel.com --to=intel-gfx@lists.freedesktop.org 0001-libdrm-fourcc-Add-formats-R8-RG88-GR88.patch
```

* if more patches. Be sure you only have your new patches present in the folder
```
git send-email --smtp-server=smtp.intel.com --to=dri-devel@lists.freedesktop.org --cc=intel-gfx@lists.freedesktop.org *.patch
```

* If you need to add new versions make sure to do this
```
git format-patch HEAD^
git format-patch -v2 HEAD^ (depending on version)
git format-patch -v3 HEAD^
```

* check style error
```
./scripts/checkpatch.pl 0001-oooo
```

* check where you need to submit
```
./scripts/get_maintainer.pl 0001-drm-
```

* In `~/.gitconfig`, edit and add the below, replace with your own credentials:
```
[user]
	email = dongseong.hwang@intel.com
	name = Dongseong Hwang 
[sendemail]
         from="Dongseong Hwang <dongseong.hwang@intel.com>"
         chainreplyto = false
         smtpserver = smtp.intel.com
         smtpserverport = 25
         envelopesender = dongseong.hwang@intel.com
```

## Reference
* [Submitting Patches](https://www.kernel.org/doc/Documentation/SubmittingPatches)
* [email clients](https://www.kernel.org/doc/Documentation/email-clients.txt)
* [git-tip-of-week-patches-by-email](http://alblue.bandlem.com/2011/12/git-tip-of-week-patches-by-email.html)

# DRM development
## See log
* enable
`echo 0x3f > /sys/module/drm/parameters/debug`

* see `dmesg`
 * in ChromeOS `tail -f /var/log/messages`

## Add log
```
WARN_ON(1);
dump_stack();
printk(KERN_ERR "****** %s %d: size: %d, vm_end: %d, vm_start:%d ", __FUNCTION__,__LINE__,obj->base.size, vma->vm_end, vma->vm_start);
```


## Reference
* [01.org](https://01.org/linuxgraphics/documentation/bugs-and-debugging/tips-may-help-solve-your-issue-less-time)




# rapid linux kernel development using KVM
## Get source
* `git clone git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git`

## Build linux
* clean current tree
 * `make clean`: Delete most generated files
 * `make mrproper`: Delete the current configuration, and all generated files
 * `make distclean`: Remove editor backup files, patch leftover files and the like

* Making the default config
 * Duplicating your current config
  * `cp /boot/config-`uname -r`* .config`
  * `make menuconfig`: make `.config` meet to upstream

 * or make a default config, which may not have the options you are currently using. Run
 * ```make defconfig```

* Changing your config
 * If you need to make any changes to your configuration, you can run
 * ```make menuconfig```

* Building the kernel. It takes 1~2 min from scratch.
 * ```make -j80```
 * ```make -j80 modules```
 * ```make bzImage```

## Install and uninstall kernel
* Install kernel
 * ```sudo make O=/d/workspace/linux/build modules_install install```

* Uninstall
```
sudo rm -rf /lib/modules/kernel_version
sudo rm -f /boot/vmlinuz-kernel_version*
sudo rm -f /boot/initrd.img-kernel_version*
sudo rm -f /boot/config-kernel_version*
sudo rm -f /boot/System.map-kernel_version*
sudo update-grub
```

## Create initramfs
### simplest image
* It's copied from [Building initrds](https://blog.nelhage.com/2013/12/lightweight-linux-kernel-development-with-kvm/)
* make initrd image
```
$ cat hello.c
#include <stdio.h>
#include <unistd.h>
#include <sys/reboot.h>

int main(void) {
    printf("Hello, world!\n");
    reboot(0x4321fedc);
    return 0;
}
$ mkdir initrd
$ gcc -o initrd/init -static hello.c
$ ( cd initrd/ && find . | cpio -o -H newc ) | gzip > initrd.gz
```
* run
 * `kvm -kernel arch/x86/boot/bzImage -initrd initrd.gz -append "console=ttyS0" -nographic`

### busybox image
* Run [initramfs image maker](https://github.com/ds-hwang/initramfs-image-maker)
* run `kvm -kernel arch/x86/boot/bzImage -initrd ../work/initramfs.igz`

# Reference
* [KernelBuild](http://kernelnewbies.org/KernelBuild)
* [FirstKernelPatch](http://kernelnewbies.org/FirstKernelPatch)
* [How to install or uninstall kernel in linux](http://community.linuxmint.com/tutorial/view/1718)
* [How to create an initramfs image](http://jootamam.net/howto-initramfs-image.htm)
* [Near instant kernel development cycle with KVM](http://blog.vmsplice.net/2011/02/near-instant-kernel-development-cycle.html)