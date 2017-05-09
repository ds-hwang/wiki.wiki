# Linux graphics
[[http://moi.vonos.net/linux/graphics-stack-png.png]]
## Doc
* [Linux graphics demystified](https://keyj.emphy.de/files/linuxgraphics_en.pdf)
* [Anatomy of an Atomic KMS Driver e.g. rcar](http://events.linuxfoundation.org/sites/events/files/slides/20151005-elce.pdf)
* [POPULAR: The Linux graphics stack](http://blog.mecheye.net/2012/06/the-linux-graphics-stack/)
* [Linux graphics stack overview](http://moi.vonos.net/linux/graphics-stack/)
* [My dma-buf mmap page](https://github.com/ds-hwang/wiki/wiki/dma-buf-mmap)
* [Linux doc](https://www.kernel.org/doc/gorman/html/understand/)

# Legacy mode setting
[[https://01.org/linuxgraphics/gfx-docs/drm/_images/DOT-dade12aa9127c64406e41cdf8d7f80694c134db2.svg]]
[[https://01.org/linuxgraphics/gfx-docs/drm/_images/DOT-6445c75fc4859992454fd377127d4d309e82f09a.svg]]
## Doc
* [Linux Docs drm-kms.html](https://01.org/linuxgraphics/gfx-docs/drm/gpu/drm-kms.html)
* [jbarnes's blog](http://virtuousgeek.org/blog/index.php/jbarnes/2011/10/31/writing_stanalone_programs_with_egl_and_)
* [Why and How to use KMS](https://events.linuxfoundation.org/sites/events/files/lcjpcojp13_pinchart.pdf)

## Sample
* [my gbm es2 demo](https://github.com/ds-hwang/gbm_es2_demo)
* [dvdhrm's blog](https://dvdhrm.wordpress.com/2012/12/21/advanced-drm-mode-setting-api/) and his awesome [github code](https://github.com/dvdhrm/docs)
* famous [kmscube](https://github.com/robclark/kmscube)

# Atomic mode setting
[[https://01.org/linuxgraphics/gfx-docs/drm/_images/DOT-69c6997054dbfdfb0892fa0cab076cfd8074c7ed.svg]]
## Doc
* [Linux Docs drm-kms.html#atomic-mode-setting](https://01.org/linuxgraphics/gfx-docs/drm/gpu/drm-kms.html#atomic-mode-setting)
* Vetter's [Atomic mode setting design overview, part 1](https://lwn.net/Articles/653071/) and [part 2](https://lwn.net/Articles/653466/)
* Vetter's [migration guide](http://blog.ffwll.ch/2014/11/atomic-modeset-support-for-kms-drivers.html)
* [From pre-history to beyond the global thermonuclear war](http://ppaalanen.blogspot.com/2014/06/from-pre-history-to-beyond-global.html)
* [Youtube XDC2012 - Atomic Mode-Setting](https://www.youtube.com/watch?v=Hg-NLICrDB8) and [slide](https://www.x.org/wiki/Events/XDC2012/XDC2012AbstractRobClark-KMS/xdc2012-atomic-pagefilp.pdf)
* [phoronix collection](http://www.phoronix.com/scan.php?page=search&q=atomic+mode-setting)
* [Anatomy of atomic KMS driver](http://events.linuxfoundation.org/sites/events/files/slides/20151005-elce.pdf) and [video](https://www.youtube.com/watch?v=5uHMpjz68HE)

## Sample
* famous [kmscube](https://github.com/robclark/kmscube)
* [igt kms_atomic.c](https://cgit.freedesktop.org/xorg/app/intel-gpu-tools/tree/tests/kms_atomic.c) and [patch: Add COMIT_ATOMIC to	igt_display_commit2()](https://lists.freedesktop.org/archives/intel-gfx/2016-January/085397.html)
* [cros drm-tests atomictest.c](https://chromium.googlesource.com/chromiumos/platform/drm-tests/+/master/atomictest.c)