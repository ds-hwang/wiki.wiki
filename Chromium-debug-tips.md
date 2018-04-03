# ChromeOS
## hook up gdb to the gpu-process
* Edit `/etc/chromeos_dev.conf` and add `--disable-gpu-watchdog`. (so that when gdb breaks due to a problem you can step in/on and cause the gpu hang).
* Reboot
* Login to the system
* Start running the use case
* On your development setup inside chroot (this is assuming you successfully build eve)
  * `$ gdb-eve --board=eve --remote <ip addres of target system> --attach gpu-process`