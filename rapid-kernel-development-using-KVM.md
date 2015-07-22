# Get source
* `git clone git://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git`

# Build linux
* Making the default config
 * Remember, a default config may not have the options you are currently using. Run
```make defconfig```

* Changing your config
 * If you need to make any changes to your configuration, you can run
```make menuconfig```

* Building the kernel. It takes 1~2 min from scratch.
```make -j 80```



make clean && make distclean && make mrproper

# Reference
* [KernelBuild](http://kernelnewbies.org/KernelBuild)
* [FirstKernelPatch](http://kernelnewbies.org/FirstKernelPatch)