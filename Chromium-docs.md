## GPU roadmap in Chromium
* [GPU architecture roadmap by Chromium-dev](http://www.chromium.org/developers/design-documents/gpu-accelerated-compositing-in-chrome/gpu-architecture-roadmap)

## Basics
* [GPU Accelerated Compositing in Chrome](http://dev.chromium.org/developers/design-documents/gpu-accelerated-compositing-in-chrome)
* [Compositor Thread Architecture](http://dev.chromium.org/developers/design-documents/compositor-thread-architecture)
* [Multithreaded Rasterization](http://www.chromium.org/developers/design-documents/impl-side-painting)
* [Video Playback and Compositor](http://www.chromium.org/developers/design-documents/video-playback-and-compositor)
* [Chromium Graphics](http://www.chromium.org/developers/design-documents/chromium-graphics)

## Work in progress
* [The Future Design of Blink Compositing Updates](https://docs.google.com/a/intel.com/document/d/16beTnE-ovImtDgNZElo7PR0VzNyz3zGuJFiGf1TMTiE/edit)
* [Ubercompositor](https://docs.google.com/a/intel.com/document/d/1ziMZtS5Hf8azogi2VjSE6XPaMwivZSyXAIIp0GgInNA/edit#)
 * [Mac delegated rendering](https://sites.google.com/a/chromium.org/dev/developers/design-documents/chromium-graphics/mac-delegated-rendering)
* [OutputSurface for ModeSwitching in CC](https://docs.google.com/a/intel.com/document/d/1YcEU09zkVvg86C05MbLjeKFLIG1p693Fl1gwol4wT5c/edit#)
* [Surfaces](https://docs.google.com/a/intel.com/document/d/1RxbffpK_GxPtZscXgIEN0N9ZT7IC8BObnbx9ynw92qg/edit)
 * [Surfaces published](http://www.chromium.org/developers/design-documents/chromium-graphics/surfaces)
* [Brainstorming Compositor CPU Cost Reduction](https://docs.google.com/a/intel.com/document/d/1WqxdSB1jnwZZv8crH-TfNLEwl_yYHNI91B2fkBAXMgo/edit#heading=h.55grm19hlikl)
* Scheduler Overhaul
 * [Phase 1](https://docs.google.com/a/intel.com/document/d/1LUFA8MDpJcDHE0_L2EHvrcwqOMJhzl5dqb0AlBSqHOY/edit#)
 * [Phase 2](https://docs.google.com/document/d/1VJf2busac85FRQYXhn8hdc-x4yp77JUroTrY-_sj5Ck/edit)
 * [BufferedInputRouter (Defunct)](https://docs.google.com/a/intel.com/document/d/1CAOBAiodu8HojJX7x5aTYZq0EORGmXZoNPxUhuToG_I/edit#heading=h.30fbj1j9p434)
 * [How to route input events if iframes span processes](https://docs.google.com/a/intel.com/document/d/1EpF72MSBPLu8s02S1Yc9c4MS88K2174jkp-xBLISK2Y/edit#heading=h.h4a7cxyn1cm0)
 * [Chrome Frame Synchronization](https://docs.google.com/a/intel.com/presentation/d/1q2WU0LusCyQFKDMjOSWLj3xGeOxMWmLzConrC8euJpA/edit#slide=id.p)
 * [GPU Service Scheduling Latency](https://docs.google.com/a/intel.com/document/d/1hjVckIpb9WBE7A9HUxAmutRJEgSkZO_JAFfgwOE-8NE/edit#heading=h.8n022yi38aij)
 * [Scheduler testing using synthetic delays (great seq. diagram)](https://docs.google.com/a/intel.com/document/d/17yhE5Po9By0sCdM1yZT3LiUECaUr_94rQt9j-4tOQIM/edit)
 * [State of GPU Scheduling](https://docs.google.com/document/d/15gbHgXPyhSlNu1Ku9HF-of8BNOpvsziV1F8IE-kRax4/edit#)
 * [Unified BeginFrame](https://docs.google.com/presentation/d/1S9QntwRBa89ktD0npMjclTL77h_RysOBoyNsk5O6ctk)
 * [Rendering for “Glass Time”](https://docs.google.com/presentation/d/1oKEunkaeiTwznGaIX_yIhe6HPfZBXhtv8r5J5hz52UI)
* Input
 * [ZilCh (Zero Input Latency Chrome)](https://docs.google.com/a/intel.com/document/d/1HmS0YQtWg2ToY67fE8A33PJUyPSwGUwUCLMk_zjK7ik/edit)
 * [VSync-Aligned Buffered Input
](https://docs.google.com/document/d/1L2JTgYMksmXgujKxxhyV45xL8jNhbCh60NQHoueKyS4)
* Chrome GPU Rasterization
 * [Phase1](https://docs.google.com/a/intel.com/document/d/1Vi1WNJmAneu1IrVygX7Zd1fV7S_2wzWuGTcgGmZVRyE/edit#)
 * [Phase2](https://docs.google.com/a/intel.com/document/d/1ZWOgutW0RxsTj7oatw7W04sdv_AnKZnMt3z3KikoDQo/edit#heading=h.w4tmmds36w6q)
 * [Ahead of time image decoding in Ganesh](https://docs.google.com/a/intel.com/document/d/1aRms3eSMHNYU1VQXKun6iiwifSTw0gLmHyDLNlTU85U/edit?token=AC4w5Vi4NIX7jre2lzrwvrxrvv_oUhbduQ:1416490601864&skipDomain=false#heading=h.kxon35lxe3h3)
 * [Explicit Compositor Image Pre-decode](https://docs.google.com/document/d/1LXn3Vn1qQVwyxX4ow4EnWHUA1z0zQCpxL3wSNCuAqAE/edit#)
* Texture upload
 * [Zero-Copy Design](https://docs.google.com/a/intel.com/drawings/d/1lNiHCdW4057Ke_0GNhtlmDjAKo9do7HXe_dbVWktasg/edit?pli=1)
 * [GpuMemoryBuffer](https://docs.google.com/a/intel.com/document/d/1SaTYTBvHWWDKA3MPJPpQ-79RNgdS4Xu4g3KiD39VQjU/edit#heading=h.98tb09wdz4gu)
 * [Texture Updates](https://docs.google.com/a/intel.com/document/d/1J4lpHqVw9CmIiM3BeVCRT-SIzDcy-EWfUGBjP0yR_S8/edit#heading=h.5wo9e4f10bv2)
 * [Partial Texture Updates with Uber+Ganesh](https://docs.google.com/a/intel.com/document/d/1yvSVVgJ8bFyWjXGHpb8wDNtGdx8W5co7W0gbzjdFRj0/edit#heading=h.8if3jf64k65p)
 * [Texture Compression in Chromium](https://docs.google.com/a/intel.com/document/d/1WdA0ir5J5gzhJ1yizDOigVG1lIQRolaLtI4CWEWcj5g/edit#heading=h.q5qcdlrj90sz)
* [Tile Prioritization Design](https://docs.google.com/a/intel.com/document/d/1tkwOlSlXiR320dFufuA_M-RF9L5LxFWmZFg5oW35rZk/edit#heading=h.9xrmglkazq29)
* [Better Video Frame Scheduling](https://docs.google.com/a/intel.com/document/d/1xauQd5Tt2MuM82MAwIqIW7IEkVj4VnjWBB-zUODfERQ/edit?pli=1#heading=h.8st0u1s3qv1g)
* [Graphics Context Eviction](https://docs.google.com/a/intel.com/document/d/182Z4hVGa_lmDV5gYtzevyEelpgenTouqhLjh0eqkWsg/edit#heading=h.jcrsubd64icn)
* [Chromium NV_path_rendering integration design](https://docs.google.com/a/intel.com/document/d/1bpmw-VPEdODdtkNLMPUVzliFOMvTNENwuEs5zNOOEDo/edit)
* [Slimming Paint](https://sites.google.com/a/chromium.org/dev/blink/slimming-paint)
 * [Design doc](https://docs.google.com/a/intel.com/document/d/1w9vjJSV9Itk9UjhuaOMIIhd_LDYAfHbMepkwV5ZNPUI/edit#heading=h.gcmtb6aof29f)
 * [Slide on BlinkOn3](https://docs.google.com/a/intel.com/presentation/d/1zpGlx75eTNILTGf3s_F6cQP03OGaN2-HACsZwEobMqY/edit#slide=id.p)
 * [Slimming Paint v2](https://docs.google.com/document/d/1gUCU_bY0FNGJ2cJ1NWPyZz0nvMVH8FrUNvSZfKYfBVM/edit#heading=h.nqe1a7seyxiq)
 * [Representation and implementation of Paint Lists in Blink](https://docs.google.com/a/intel.com/document/d/1fWvFIY41BJHtB4qBHw3_IZYqScurID4KmE2_a6Be0J4/edit#heading=h.li8ekvua4l0d)
 * [Layerization based on display lists](https://docs.google.com/a/intel.com/document/d/1L6vb9JEPFoyt6eNjVla2AbzSUTGyQT93tQKgE3f1EMc/edit#heading=h.dzvfidxapjif)
* [UIWorker Explainer VERY WIP](https://docs.google.com/a/intel.com/document/d/1XqGkqqoLIYuotk4uvKMES5BgKSLmirRu0tHZmPoEIbI/edit#)
* Ozone
 * [OZONE Implementation using KMS/DRM](https://docs.google.com/a/intel.com/document/d/1P99c6ygzVWPP2f2m2wtWS3XRnsBYy6Po3ydNfwtsgMU/edit)
 * [Ozone & Freon: video playback benchmark](https://docs.google.com/document/d/1v1gqaaZhOcghcfKM_qNyILGee2Eaq-hoqItfZ57X0tc)

## Android
* [Improved vsync scheduling for Chrome on Android](https://docs.google.com/document/d/16822du6DLKDZ1vQVNWI3gDVYoSqCSezgEmWZ0arvkP8/edit?pli=1)
* [Synchronous compositing for WebView](https://docs.google.com/a/intel.com/document/d/1jw9Xyuovw32NR73u6uQEVk7-fxNtpS7QWAoDMJhF5W8/edit)
* [HTML5Video on Chromium Android Analysis](https://docs.google.com/a/intel.com/document/d/1vzPIW0gAhI3m51ozwSY6g2Hz1wzWLOs3GaPGy9Y4y8w/edit)

## Blink
* [The Future Design of Blink Compositing Updates](https://docs.google.com/document/d/16beTnE-ovImtDgNZElo7PR0VzNyz3zGuJFiGf1TMTiE/edit#heading=h.8yfxxrv2a8s4)
 * [Patch Roadmap for Squashing](https://docs.google.com/a/intel.com/document/d/1eYVFvIO9JiXFXIPu1Dr7aAxX1uW5mCyhmW0ZDP4Ya98/edit)
 * [Inflated Bounds and Overlap Testing](https://docs.google.com/document/d/1UNwT8VikUgwAKpv_DspVn-pMvmYM9nXLFj_3HBK_OU4/edit#heading=h.a2id7a3cr30h)
* Blink RenderLayer
 * [Compositing in Blink / WebCore](https://docs.google.com/presentation/d/1dDE5u76ZBIKmsqkWi2apx3BqV8HOcNf4xxBdyNywZR8/edit#slide=id.p)
 * [Compositing in Blink: Recap, update, and squashing](https://docs.google.com/a/intel.com/presentation/d/1WOhbWLkhMyo4vZUaHq-FO-mt0B2sejXw-lMwohD5iUo/edit#slide=id.g2a949df15_00)
* [Autosizing Behavior Proposals](https://docs.google.com/a/intel.com/document/d/1ZDTJ--IX7qI5QuKMo6aItaZeRuRQajj4GEIB4bCNd-Y/edit)
* [State of Fonts & International Layout in Blink](https://docs.google.com/document/d/10k5kK_9DAZFkHDK_tGgFiXzyvBu6uZFdPwxShIi5pTk/edit)
* [Mac Impl Thread Scrolling](https://docs.google.com/a/intel.com/document/d/1ePfdAkOKh7DMc7UBOyyXrkmf_25e-d8zTJktAGHtcTw/edit)

## BlinkOn
* [BlinkOn1 2013](https://docs.google.com/a/intel.com/document/d/1SDBS1BUJHdXQCvcDoXT2-8o6ATYMjEe9PI9U2VmoSlc/edit#heading=h.9swi32bvcplx)
* [BlinkOn2 2014 2Q](https://docs.google.com/a/intel.com/document/d/1Cd65JxSFqybVfTCCSkz46uEBqV4P2bWJlfJcSJ4qqnI/edit#)
* [BlinkOn3 2014 4Q](https://docs.google.com/a/intel.com/document/d/1m6JNcFYnwJ0I7OWHrs-meO6820oM_5q9jSELOPDAQnc/edit#heading=h.rx77pwie3tnj)
* [BlinkOn4 2015 2Q](https://docs.google.com/document/d/1ga5lPyCxQ0G7deJWDZPSbVvewG7cRdT6Qi-pHXUDgkg/edit#)
* [BlinkOn9 20178](http://bit.ly/blinkon9-info),[presentation](https://docs.google.com/spreadsheets/d/1WrbTcTLskQBX1r4QIoEFUnZY1yPWT7cIYn-kvWCbelc/edit?ts=5ad688a5#gid=0), [lightning Talks](https://docs.google.com/spreadsheets/d/1DovPnWWSXuG8PRyN-HT7R9gZ4PLihly5ZepqZJ3vmAc/edit#gid=0)

### Done
* [A Layer-based Solution for Fixed Position Elements and Scrollbars Under Pinch Zoom](https://docs.google.com/document/d/1KewSqexq4Pd99RUFB-yVoUIJocB1RDyQvcTLi9uOV8E/edit#heading=h.pz46bvwwfbf7)
* [High-DPI, Subpixel Text Positioning, Hinting](https://docs.google.com/document/d/1wpzgGMqXgit6FBVaO76epnnFC_rQPdVKswrDQWyqO1M/edit#heading=h.bjsw53t8jqke)
* [Inflating Animation and Scrolling Bounds](https://docs.google.com/a/intel.com/document/d/11z382olEzbtTRa2J-QL433DMQV-uucT6Dh4vXr2FK8A/edit#)
* [Accelerated overflow scrolling](https://docs.google.com/a/intel.com/document/d/1Ln57_v6_4RmuuvtWnpsfBOUeDFrPsYNFW13dwuQ8UD8/edit)
* [Scrolling: How are we doing today?](https://docs.google.com/a/intel.com/document/d/19oq5ARkUqp5F4OeWIa7qxHTsPef2x17Br8bMVz4jkI4/edit)
* [Improving JavaScript-driven CSS Transition Chaining](https://docs.google.com/a/intel.com/document/d/1xoKuAD98bq2nIbziW-EKMXFPQlaTt8qBVRBi9fInS7Q/edit#heading=h.mf995qkli9bj)
* [Video Shutdown Paths](https://docs.google.com/a/intel.com/document/d/1rq0NfYG_cHUSLF9Gl_YmMsWEbvwRf-vPNL0CqXZtTfc/edit#heading=h.8lwplouqnhc6)
* [Design Doc: Responding to Low VRAM Situations in Chromium](https://docs.google.com/a/intel.com/document/d/1uqPJof84dhw6WGcdZKmUGwbYa89ZEy4xKSGLTMNW07k/edit)

## Skia
* [Path Ops](https://docs.google.com/presentation/d/1UtkdHuq_OXjbRAf4z7pEN8N7qtOUSVmVjvVKChySOys/edit#slide=id.p)
 * [Video](https://www.youtube.com/watch?v=OmfliNQsk88)
* Improve SkPicture perf
 * [Short term RenderObject::Paint() Improvements](https://docs.google.com/a/chromium.org/document/d/1XBs870vLhJaDRAenV8wWyLU6viPOc9-nrNMKHq8S89M/edit#)
 * [SkPicture Caching in Blink](https://docs.google.com/a/chromium.org/document/d/1ElXQH1hyDg-3b9VZ-7tGJb0AKkfjFFnGuEulRLLCfsU/edit#heading=h.9hq0c4uzy61o)

## Mozilla
* [Gralloc](https://wiki.mozilla.org/Platform/GFX/Gralloc)

## OpenGL
* [ANGLE](https://docs.google.com/a/intel.com/presentation/d/1CucIsdGVDmdTWRUbg68IxLE5jXwCb2y1E9YVhQo0thg/pub?start=false&loop=false#slide=id.g26efd2cf6_0178)
* [GL NV Path Rendering](http://developer.download.nvidia.com/assets/gamedev/files/GL_NV_path_rendering.txt)