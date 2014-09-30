# Install
* disable secure & fast boot and activate UEFI boot on BIOS
* http://askubuntu.com/questions/491276/cannot-boot-ubuntu-14-04-64-bit-via-live-usb

# Proxy
* [setting "ignore-hosts" on system](http://askubuntu.com/questions/435163/how-to-make-ubuntu-honor-ignore-hosts-proxy-settings-for-ipv6)
* setting bashrc
```
export http_proxy=http://proxy-ir.intel.com:911
export https_proxy=$http_proxy
export ftp_proxy=$http_proxy
export socks_proxy="proxy-socks.jf.intel.com:1080"
export all_proxy=$socks_proxy
export no_proxy=intel.com,.intel.com,10.0.0.0/8,192.168.0.0/16,127.0.0.0/8,localhost
```

# Copy configurations
```
.bashrc
.gbs.conf
.gdbinit
.gitconfig
.gyp/
icecc.conf
.npmrc
.ssh/
.viminfo
.vimrc
```

# Indicator
* [System monitor](http://www.addictivetips.com/ubuntu-linux-tips/view-network-memory-and-cpu-usage-from-system-tray-in-ubuntu-linux/)
* [weather](http://www.noobslab.com/2013/01/install-my-weather-indicator-in-ubuntu.html﻿)

# visudo
* copy ```sudoers sudoers.d/```

# heroku
* [Getting Started with Node.js on Heroku](https://devcenter.heroku.com/articles/getting-started-with-nodejs#set-up)
* [Clone the Repository](https://dashboard-next.heroku.com/apps/browsertests/code)

# wayland
* ```sudo apt-get install libxkbcommon-dev weston libwayland0```