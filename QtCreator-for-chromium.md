# Reference
* [chromium qtcreator](https://chromium.googlesource.com/chromium/src/+/master/docs/qtcreator.md)
* [Alexis's style](https://github.com/darktears/wiki/wiki/QtCreator-for-Chromium)
* [Shortcut](https://wiki.qt.io/Qt_Creator_Keyboard_Shortcuts)

# ChromeOS build setup
* Based on [Simple Chrome](https://chromium.googlesource.com/chromiumos/docs/+/master/simple_chrome_workflow.md)
* create `autoninja.sh` because `cros` cannot understand additional args of cmd :'(
```
dshwang:src(ozone_fullscreen)> cat autoninja.sh 
autoninja -C out_amd64-generic/Release/ chrome chrome_sandbox nacl_helper
```
* create `qninja` which QtCreator will use.
```
> cat qninja 
#!/bin/sh
cd /home/dshwang/chromium/src/
/home/dshwang/chromium/depot_tools/cros chrome-sdk --board=amd64-generic --nogoma --clang ./autoninja.sh >&2
cd -
```
* QtCreator > Projects
  * change build directory to `/home/dshwang/chromium/src/`
  * add 'Custom Process Step', whose Command is `./qninja`
  * add `/home/dshwang/chromium/depot_tools/` to Path of Build Environment
