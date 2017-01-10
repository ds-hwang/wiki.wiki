* Discovery Options in CDT is deprecated. So [old way](http://luxtella.blogspot.com/2013/06/extract-path-and-symbols-from-chromium.html) doesn't work anymore.
* Need to use Eclipse build but it's burdensome, so take advantage of dry-run.

## Build setting
* go to `C/C++ Build`
* `Build command` is `/home/dshwang/chromium/depot_tools/ninja -C out/Debug -v -n`
* in `Behavior` tab, check `Enable parallel build`
* `Build (Incremental build)` is `chrome`
* Run build project!

## Parse Paths and Macros
* Refer (Setting Up Include Paths and Macros for C/C++ Indexer)[http://www.eclipse.org/community/eclipse_newsletter/2013/october/article4.php]
* go to `C/C++ General > Preprocessor Include Path, Macros etc.`
* click `Providers` tab, and click `CDT GCC Build Output Parser`
* `Compiler command pattern` is `.*(clang)|(clang\+\+)`
* click `Apply`

# ENJOY