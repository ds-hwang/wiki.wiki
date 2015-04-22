* My opinion: It's so burdensome. After this course, you might like Tizen more...
 * Major reasons:
 * You can not launch your custom chrome in command line. What you can do is to reboot everytime.
 * Emerge, chromium os and Gentoo build tool, is so slow to build & package.
* Target listener: chromium dev to want to test their changes on real device.
* Why this wiki is needed?: [Build Chromium for Chromium OS](http://www.chromium.org/chromium-os/how-tos-and-troubleshooting/building-chromium-browser) covers only generic x86/amd64/arm, not real device. and there is no document about it.
 * Although Ryan Cui improve [ChromeSDK and --sdk-path option](http://code.metager.de/source/history/google/chromiumos/chromite/lib/gs.py), there is not official document.
* I explain for peppy (Acer C720/C720P) but it can be applied for [all devices](http://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices).
* I made it on Ubuntu 14.04. I guess it could work fine on 12.04

# Build image and flash to the device
* Follow [Chromium OS Developer Guide](http://www.chromium.org/chromium-os/developer-guide#TOC-Making-changes-to-packages-whose-source-code-is-checked-into-Chromium-OS-git-repositories) until installing Chromium OS on your Device. It works well for peppy also.
* Don't read [Quick Start Guide](http://www.chromium.org/chromium-os/quick-start-guide). It makes you confused.
* Intel employee: Don't read [Intel 'Getting Started With Chrome OS' Guide](https://otc-chromeos1.jf.intel.com/wiki/getting-started-chromeos.html). The internal repo seems to be not maintained. It wastes my 1 day.
* You probably run following commands in chroot.

## Get the source code
```
host $ cd ${HOME}/chromiumos
host $ repo init -u https://chromium.googlesource.com/chromiumos/manifest.git --repo-url https://chromium.googlesource.com/external/repo.git [-g minilayout]
host $ repo sync
```
Optional: Add the "-g minilayout" option to do a minilayout checkout.
## Make your image
* First of all, explain how to build image using chromium tar from cloud. If you want to use local chromium source tree, see next chapter.

```
$ cros_sdk 
```
Now you're in the chroot environment.

```
chroot $ export BOARD=amd64-generic_freon
chroot $ setup_board --board=${BOARD}
chroot $ set_shared_user_password.sh
chroot $ build_packages --board=${BOARD} --nowithdebug 
```
If you supply --nowithdebug, then  NDEBUG will be defined and the debugging constructs will be removed.
```
chroot $ build_image --board=${BOARD} --noenable_rootfs_verification test
```
### Option l: check if the image is good
```
chroot $ get_latest_image.sh --board=${BOARD}
chroot $ mount_gpt_image.sh --board=${BOARD} -f $(./get_latest_image.sh --board=${BOARD})
chroot $ mount_gpt_image.sh --board=${BOARD} -u
```
### Option 2: make a qemu image to run it on your PC.
```
./image_to_vm.sh --board=${BOARD} [--test_image]
```
See below section how to launch the image on qemu

## Make a bootable usb drive
/mnt/host/source/src/build/images
```
cros flash usb:// $(./get_latest_image.sh --board=${BOARD})/chromiumos_test_image.bin
```
* For more overlays, refer to `./src/overlays`
 * Personally, I'm interested in `amd64-generic`, `amd64-generic_freon`, `peppy`, `peppy_freon`

## After repo sync
* You don't need to run setup_board again, although it's really small part.
```
~/trunk/src/scripts/update_chroot
export BOARD=amd64-generic_freon
./build_packages --board=${BOARD} --nowithdebug
...
```

# Build Chromium and deploy
I guess there is a better way but it is the best way among what I found.

## Build
### Background
* chrome os build system does not build chromium actually. It just downloads pre-built chromium from gs server during `./build_package`.
 * this file include your chrome. `~/chromiumos/chroot/build/peppy/packages/chromeos-base/chromeos-chrome-37.0.2006.4_rc-r1.tbz2`
 * If wanna know more, see [Portage Build FAQ](http://www.chromium.org/chromium-os/how-tos-and-troubleshooting/portage-build-faq#TOC-What-does-build_packages-actually-d)

* If you want to build your own change, you need to touch [cros_workon](http://www.chromium.org/chromium-os/developer-guide#TOC-Making-changes-to-packages-whose-source-code-is-checked-into-Chromium-OS-git-repositories), because it requires to know how Gentoo distribution is packaged.
 * However, chromium provides convenient hack for you to not need to make your own branch.

### Build
#### Standard way
* Chromium ebuild defines `CHROME_ORIGIN` for chromium dev.
 * See `~/src/third_party/chromiumos-overlay/chromeos-base/chromeos-chrome/chromeos-chrome-9999.ebuild`
 * Enter chroot with --chrome_root option to inform the location of your chromium checkout.
```
$ cd $HOME/chromiumos
$ cros_sdk --enter --chrome_root=$HOME/chromium
```
 * Now that you are inside the chroot. Create chromium os image from `build_packages` step. CHROME_ORIGIN=LOCAL_SOURCE inform chromium os build system to build chromium using your chromium checkout.
```
$ export CHROME_ORIGIN=LOCAL_SOURCE
$ export BOARD=amd64-generic_freon  # or peppy or peppy_freon
$ ./build_packages --board=${BOARD} --nowithdebug
$ ./build_image --board=${BOARD} --noenable_rootfs_verification test
// use test instead of dev to deploy via ssh
... // more
```
 * Install & reboot chromebook to test

* You need additional 16GB
 * out_peppy ~13G: `~/chromiumos/chroot/var/cache/chromeos-chrome/chrome-src/src/out_peppy`
 * debug symbols ~2G: `~/chromiumos/chroot/build/peppy/usr/lib/debug/opt/google/chrome`

#### package build
 * If you want to build a single package, instead of running buid_packages you can manually run emerge. For instance the chromium package can be built with:
```
$ export CHROME_ORIGIN=LOCAL_SOURCE
$ emerge-peppy chromeos-base/chromeos-chrome
```
 * However, above command rollback your local source to release branch :( Don't do that.
 * It takes 15 min when you change one line in chromium source code. :(

#### Build only chromium
 * If you don't add/remove any file, you can
```
# inside chroot
~/trunk/src/scripts $ cd ~/chrome_root/src/
~/chrome_root/src $ ninja -C c/Release chrome
```

#### Build Simple chromium
* you have an image now. time to follow [Build Simple Chromium](http://www.chromium.org/chromium-os/how-tos-and-troubleshooting/building-chromium-browser) if you build amd64-generic or amd64-generic_freon
 * you can build it outside chroot after gyp_chromium once, which means you can use icecc.
 * don't forget `--nogoma`
 * Currently (7/Apr/15), it works only for amd64-generic. Unfortunately, amd64-generic_freon doesn't work :(
```
> cros chrome-sdk --board=amd64-generic --nogoma
```

### Booting and getting to a command prompt
* Plug the USB stick into the machine and reboot.
 * First, you need to enable developer mode on your chrome book: [How to enable developer mode on Acer C720](http://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices/acer-c720-chromebook)
* At the dev-mode warning screen, press Ctrl-U to boot from the USB.
* Switch to terminal, Ctrl-Alt-F2 ```[ Ctrl ] [ Alt ] [ => ]``` 
 * the [ => ] key is the right-arrow key just above the number 3 on your keyboard.
* Login as chronos, password test0000.
* Get back to the browser. Just press: ```[ Ctrl ] [ Alt ] [ <= ]```

#### Deploy (generic)
```
# in host. e.g. deploy to amd64-generic_freon
> cd ~/chromiumos/chroot/var/cache/chromeos-chrome/chrome-src/src
> ~/chromiumos/chromite/bin/deploy_chrome --board=amd64-generic --build-dir=out_amd64-generic_freon/Release --to=10.10.15.136

# deploy to qemu
> ~/chromiumos/chromite/bin/deploy_chrome --board=amd64-generic --build-dir=out_amd64-generic_freon/Release --to=dshwang-INTEL -p 9222
```
* It works only for amd64-generic :(

#### Deploy (hack)
Copying chrome executable file into chromebook.
* Remount and prepare in device
```
localhost $ ssh root@10.10.15.136

# Remount your root for rw
cros $ mount -o remount,rw /dev/root /

# Backup
cros $ cd /opt/google/chrome/
cros $ mv chrome chrome_bak

```

* Copy via scp
```
localhost $ cd ~/chromiumos/chroot/var/cache/chromeos-chrome/chrome-src/src

# Before scp, you might want to strip to reduce size 2G -> 0.2G
localhost $ strip out_peppy_freon/Release/chrome
localhost $ scp out_peppy_freon/Release/chrome root@192.168.43.175:/opt/google/chrome/chrome
```

## Run

### Run image on KVM
* See [Running a Chromium OS image under KVM](http://www.chromium.org/chromium-os/how-tos-and-troubleshooting/running-chromeos-image-under-virtual-machines)
* Enabling native virtualization in BIOS
 * `sudo apt-get install qemu-kvm libvirt-bin virt-manager virtinst python-libvirt`

* Run qemu
```
> cd ~/chromiumos/src/scripts
> ./bin/cros_start_vm --image_path  ../build/images/amd64-generic_freon/latest/chromiumos_qemu_image.bin

# ssh
> ssh root@dshwang-INTEL -p 9222 -o StrictHostKeyChecking=no

# scp
> scp -P 9222 ./vgem_fb_test root@dshwang-INTEL:/opt/google/chrome/
```
* NOTE: host ip is 10.0.2.2

* mount host folder on qemu
```
# sshfs -o idmap=user dshwang@10.0.2.2:/home/dshwang/chromium /opt/google/chrome/remote/
```

* Trouble shooting
 * I encountered following error: "Could not initialize SDL(No available video device) - exiting"
 * The solution is to add "Defaults env_keep+="DISPLAY XAUTHORITY" after executing 'sudo visudo'.
 * Both env variables should be passed to sudo. I don't know why.

### SSH
```
> ssh chronos@10.10.15.136
or > ssh root@10.10.15.136
Password: test0000
```

### LOG
* Logs are stored in
```
# /var/log/chrome/chrome # what you want
# /var/log/messages
# /var/log/ui/ui.LATEST.
# /home/chronos/user/log/chrome # some browser process log. why?
cros $ tail -f /home/chronos/user/log/chrome /var/log/chrome/chrome
```
* How to log 
```
LOG(WARNING) << error_message;
VLOG(1) << "Got display added event for ";
NOTIMPLEMENTED();
```

### Run chrome
* Restart chrome
```
# Restart the UI via:
cros $ restart ui

# However, killing chrome is faster because the watchdog restarts chrome automatically.
cros $ killall -9 chrome
```
* refer to [chrome os debugging](https://www.chromium.org/chromium-os/how-tos-and-troubleshooting/debugging-tips) for more information

* Command line
```
# Change the following file (read the comments in the file for more details)
cros $ vi /etc/chrome_dev.conf

# killall is not sufficient
cros $ restart ui
```

* remove rootfs verification
 * After failing to start ui repeatedly, sometimes rootfs is locked.
```
cros $ /usr/share/vboot/bin/make_dev_ssd.sh --remove_rootfs_verification
```

* Trouble shooting: after `gclient sync` your chromium, I recommend to bake an image again. Otherwise, you might waste your several hours like me :(

## Faster build hack
* If you want to know useless hacks, see [[Build-Chromium-for-Chromium-OS-and-Deploy-to-real-device.-(deprecated)#build-chromium-and-deploy]]

# Contact
Send me at dongseong.hwang(at)intel.com if you know a better way.

# Reference
* [Chromium OS Developer Guide](http://www.chromium.org/chromium-os/developer-guide)
* [Build Simple Chromium](http://www.chromium.org/chromium-os/how-tos-and-troubleshooting/building-chromium-browser)
* [Debugging tips](http://www.chromium.org/chromium-os/how-tos-and-troubleshooting/debugging-tips)
* [ChromeOS by Triplett](https://events.linuxfoundation.org/sites/events/files/slides/chrome.pdf)
* https://www.chromium.org/chromium-os/poking-around-your-chrome-os-device
* [Directory Structure](https://www.chromium.org/chromium-os/developer-guide/directory-structure)
* [Debugging tips](https://www.chromium.org/chromium-os/how-tos-and-troubleshooting/debugging-tips)
* [Running a Chromium OS image under KVM](https://www.chromium.org/chromium-os/how-tos-and-troubleshooting/running-chromeos-image-under-virtual-machines)