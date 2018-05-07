# Depricated
* I moved to qtcreator lol
* [chromium qtcreator](https://chromium.googlesource.com/chromium/src/+/master/docs/qtcreator.md)
* [Alexis's style](https://github.com/darktears/wiki/wiki/QtCreator-for-Chromium)

# Eclipse
* Discovery Options in CDT is deprecated. So [old way](http://luxtella.blogspot.com/2013/06/extract-path-and-symbols-from-chromium.html) doesn't work anymore.
* Need to use Eclipse build but it's burdensome, so take advantage of dry-run.

## Build setting
* Go to `C/C++ Build`
* In `Build directory`, click `Workspace` and choose `out/Debug`
* `Build command` is `/home/dshwang/chromium/depot_tools/ninja -C ./ -v -n`
* In `Behavior` tab, check `Enable parallel build`
* `Build (Incremental build)` is `chrome`
* Run build project!

## Parse Paths and Macros
* Refer [Setting Up Include Paths and Macros for C/C++ Indexer](http://www.eclipse.org/community/eclipse_newsletter/2013/october/article4.php)
* Go to `C/C++ General > Preprocessor Include Path, Macros etc.`
* Click `Providers` tab, and click `CDT GCC Build Output Parser`
* `Compiler command pattern` is `.*(clang)|(clang\+\+)`
* Check `Project` in `Container to keep discovered entries`
* Click `Apply`

# ENJOY

# More indexer settings
* [chromium eclipse cdt](https://chromium.googlesource.com/chromium/src/+/lkgr/docs/linux_eclipse_dev.md)
* need more exclude
```
out_.*|\.git|Release|LayoutTests|buildtools|native_client|android_tools|debian_.*|ubuntu_.*|third_party|
```