# Node.js
* `npm config set registry=http://registry.npmjs.org/`

# Git
* https://opensource.intel.com/linux-wiki/Using_git
 * add .bashrc `export GIT_PROXY_COMMAND=/home/dshwang/bin/proxy_cmd.py`
* [Using_git_with_a_proxy](http://elinux.org/Using_git_with_a_proxy)
* [heroku](http://stackoverflow.com/questions/10555546/error-in-git-push-heroku-master-through-ssh-behind-proxy)

## git@
* add ssh exception
```
Host github
  ProxyCommand socks-gw %h %p
  HostName github.com
  User git
  IdentityFile "~/.ssh/id_rsa.pub"
```

# SVN
* https://groups.google.com/a/chromium.org/forum/#!msg/chromium-dev/czLBQAhdKN4/zojF83P9g_AJ
 * `> tsocks svn `

# ICECC
* block zombie
```
> telnet 10.237.72.31 8766
 blockcs <ip>
```

# cmd on Windows
* run cmd as admin mode
* `> netsh winhttp import proxy ie`
* [reference](http://winplat.net/post/2012/04/06/Configure-Proxy-settings-for-WinHttp-on-Windows-2008-R2-and-Windows-7.aspx)

# Ubuntu
* Use dconf-editor
* [ignore hosts](http://askubuntu.com/questions/435163/how-to-make-ubuntu-honor-ignore-hosts-proxy-settings-for-ipv6)
* vi /etc/apt/apt.conf
```
Acquire::http::proxy "http://proxy/";
Acquire::https::proxy "https://proxy/";
Acquire::ftp::proxy "ftp://proxy/";
Acquire::socks::proxy "socks://proxy/";
```
* [check this troubleshooting tips](https://askubuntu.com/a/1025366/440378)

# chromium
## depot-tools
* issue
```
> git cl upload fails with following error.
third_party.httplib2.ServerNotFoundError: Unable to find the server at accounts.google.com
```

* solution
```
> cd <chromium>/depot_tools
change third_party/httplib2/__init__.py file
     def __init__(self, proxy_type, proxy_host, proxy_port,
-                 proxy_rdns=None, proxy_user=None, proxy_pass=None):
+                 proxy_rdns=True, proxy_user=None, proxy_pass=None):
```

* [tracking bug](https://code.google.com/p/googleappengine/issues/detail?id=9533#c4)

## chrome
* use following command line
```
--proxy-pac-url=http://autoproxy.***.com
```

* use intel ssl certification.
 * [certutil](http://superuser.com/a/598608)

## gsutil
* run `depot_tools/gsutil.py config`
* NOTE: When prompted for a project ID, enter 134157665460 as your project ID (this is the Chrome OS project ID).
* [Have you setup gsutil yet?](https://www.chromium.org/chromium-os/how-tos-and-troubleshooting/building-chromium-browser#TOC-Run-cros-chrome-sdk-)

# Intel google apps
* For some reason, 10.237.68.* ip is needed to initialize chrome account.

# XChat
* go to `Network > Network setup > Proxy Server`
```
Hostname: proxy.sc.intel.com
Port: 1080
Type: Socks5
UseProxyFor: IRC Server Only
```

# Eclipse
## PyDev
* PyDev interactive console requires "127.0.0.1" in no_proxy