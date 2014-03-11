# Official instruction
## telemetry test
* [Telemetry: Run Benchmarks Locally](http://www.chromium.org/developers/telemetry/run_locally#TOC-Commands-to-Run-Benchmarks)
 * `> tools/perf/run_measurement --browser=canary smoothness tools/perf/page_sets/top_25.json`
 * only googler can run above instruction. but don't worry, you can do it locally. see below.
* [Permission error when running telemetry test](https://groups.google.com/a/chromium.org/forum/#!topic/chromium-dev/7EmH-pb7IA4)
 * you can mirror `> tools/perf/record_wpr tools/perf/page_sets/top_25.json`
 * however, currently, only googler can do it.
* So all you can do is to use live sites
 * `> tools/perf/run_measurement --browser=content-shell-release smoothness tools/perf/page_sets/top_25.json --allow-live-sites`

## perf test
* [Browser Tests](http://www.chromium.org/developers/testing/browser-tests)
 * performance_browser_tests: these are perf tests that run on bots with hardware GPUs for more realistic performance characteristics. These are not sharded.
* How to run
 * build performance_browser_tests
 * `> ./out/Release/performance_browser_tests`
* Test list
```
src(master)> ./out/Release/performance_browser_tests --gtest_list_tests
ThroughputTestSW.
  DISABLED_TestURL
  CanvasDemoSW
  DISABLED_CompositingHugeDivSW
  DrawImageShadowSW
  CanvasToCanvasDrawSW
  DISABLED_CanvasTextSW
  CanvasFillPathSW
  CanvasSingleImageSW
  CanvasManyImagesSW
ThroughputTestGPU.
  DISABLED_TestURL
  Particles
  CanvasDemoGPU
  DISABLED_CompositingHugeDivGPU
  DrawImageShadowGPU
  CanvasToCanvasDrawGPU
  CanvasTextGPU
  CanvasFillPathGPU
  CanvasSingleImageGPU
  CanvasManyImagesGPU
ThroughputTestThread.
  Particles
  CanvasDemoGPU
  DISABLED_DrawImageShadowGPU
  CanvasManyImagesGPU
TabCapturePerformanceTest.
  Performance/0
  Performance/1
  Performance/2
  Performance/3
  Performance/4
  Performance/5
  Performance/6
  Performance/7
ScalingTests/TabCapturePerformanceTest.
  Performance/0
  Performance/1
  Performance/2
  Performance/3
  Performance/4
  Performance/5
```

## Frame rate test
* http://www.chromium.org/developers/testing/frame-rate-test


# Chrome Performance Dashboard
* chromium perf bot measures performance
* [Chrome Performance Dashboard](https://chromeperf.appspot.com/report?masters=ChromiumPerf&bots=linux-release&tests=cc_perftests%2F10_10_layer_tree&rev=235280&checked=core)
* you can see the list: `vi tools/perf/test-info.json`

# Let's run perf test locally.
* gpu test: content_shell is useless in this test.
 * `> ./content/test/gpu/run_gpu_test.py --browser=release run context_lost`
* blink_perf
 * run all `> tools/perf/run_measurement --browser=content-shell-release blink_perf third_party/WebKit/PerformanceTests/`
 * run single test `> tools/perf/run_measurement --browser=content-shell-release blink_perf --browser=content-shell-release third_party/WebKit/PerformanceTests/Canvas/draw-dynamic-webgl-to-hw-accelerated-canvas-2d.html`
* cc_perftests
 * all `> ./out/Release/cc_perftests`
 * some `> ./out/Release/cc_perftests --gtest_filter="LayerTreeHostPerfTestJsonReader.*"`
 * test list
```
src(master)> ./out/Release/cc_perftests --gtest_list_tests
PictureLayerTilingPerfTest.
  Invalidate
  UpdateTilePriorities
RasterWorkerPoolPerfTest.
  BuildTaskGraph
TileManagerPerfTest.
  ManageTiles
WorkerPoolPerfTest.
  ScheduleTasks
  ExecuteTasks
CalcDrawPropsMainTest.
  TenTen
  HeavyPage
  TouchRegionLight
  TouchRegionHeavy
CalcDrawPropsImplTest.
  TenTen
  HeavyPage
  TouchRegionLight
  TouchRegionHeavy
LayerTreeHostPerfTestJsonReader.
  TenTenSingleThread
  TenTenThreadedImplSide
  TenTenSingleThread_FullDamageEachFrame
  TenTenThreadedImplSide_FullDamageEachFrame
  HeavyPageThreadedImplSide
LayerTreeHostPerfTestLeafInvalidates.
  TenTenSingleThread
  TenTenThreadedImplSide
ScrollingLayerTreePerfTest.
  LongScrollablePageSingleThread
  LongScrollablePageThreadedImplSide
BrowserCompositorInvalidateLayerTreePerfTest.
  DenseBrowserUI
PageScaleImplSidePaintingPerfTest.
  HeavyPage
```

* others
 * do like above.

## compare
* load file:///[chromium]/src/tools/perf/results.html