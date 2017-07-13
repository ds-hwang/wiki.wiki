# Official instruction
## telemetry test
* [Telemetry: Run Benchmarks Locally](http://www.chromium.org/developers/telemetry/run_locally#TOC-Commands-to-Run-Benchmarks)
 * `> tools/perf/run_measurement --browser=canary smoothness tools/perf/page_sets/top_25.json`
 * only googler can run above instruction. but don't worry, you can do it locally. see below.
* [Permission error when running telemetry test](https://groups.google.com/a/chromium.org/forum/#!topic/chromium-dev/7EmH-pb7IA4)
 * you can mirror `> tools/perf/record_wpr tools/perf/page_sets/top_25.json`
 * however, currently, only googler can do it.
* So all you can do is to use live sites
 * `tools/perf/run_benchmark smoothness.key_silk_cases --browser=release --use-live-sites --also-run-disabled-tests --extra-browser-args="--force-gpu-rasterization"`
 * `tools/perf/run_benchmark smoothness.top_25_smooth --browser=release --extra-browser-args="--enable-native-gpu-memory-buffers --enable-zero-copy --disable-gpu-rasterization" --also-run-disabled-tests`
 * `tools/perf/run_benchmark smoothness.tough_texture_upload_cases --browser=release --use-live-sites --also-run-disabled-tests --story-filter=background_color_animation.html`

## perf test
* [Browser Tests](http://www.chromium.org/developers/testing/browser-tests)
 * performance_browser_tests: these are perf tests that run on bots with hardware GPUs for more realistic performance characteristics. These are not sharded.
* How to run
 * build performance_browser_tests
 * `> ./out/Release/performance_browser_tests`
* Test list
```
src(master)> ./out/Release/performance_browser_tests --gtest_list_tests
```

## Frame rate test
* http://www.chromium.org/developers/testing/frame-rate-test
* fps counter command line `--show-fps-counter --enable-logging=stderr --vmodule="head*=1"`


# Chrome Performance Dashboard
* chromium perf bot measures performance
* [Chrome Performance Dashboard](https://chromeperf.appspot.com/report?masters=ChromiumPerf&bots=linux-release&tests=cc_perftests%2F10_10_layer_tree&rev=235280&checked=core)
* you can see the list: `vi tools/perf/test-info.json`

# Let's run perf test locally.
* gpu test: content_shell is useless in this test.
 * `> ./content/test/gpu/run_gpu_test.py --browser=release run context_lost`
 * `> ./content/test/gpu/run_gpu_test.py webgl_conformance --browser=release --extra-browser-args="--ignore-gpu-blacklist" --story-filter=WebglConformance.conformance_textures --page-repeat=100`
 * [webgl conformance tests](http://www.chromium.org/developers/testing/webgl-conformance-tests)
* webgl2 conformance tests
 * run test: `./content/test/gpu/run_gpu_test.py webgl_conformance --browser=release --extra-browser-args="--ignore-gpu-blacklist --enable-unsafe-es3-apis --use-gl=egl" --webgl2-only=true -d --webgl-conformance-version=2.0.0 --story-filter=WebglConformance.deqp_functional_gles3_`
 * run chrome: `./out/Release/chrome --ignore-gpu-blacklist --enable-unsafe-es3-apis --use-gl=egl /home/dshwang/chromium/src/third_party/webgl/src/sdk/tests/deqp/functional/gles3/readpixel.html`
* gpu pixel test
 * run test: `./content/test/gpu/run_gpu_integration_test.py pixel --browser=release --test-filter OffscreenCanvasUnaccelerated2DGPUCompositing`
* blink_perf
 * run `> tools/perf/run_benchmark --browser=content-shell-release --extra-browser-args="--ignore-gpu-blacklist" blink_perf.canvas --story-filter=video`
* cc_perftests
 * all `> ./out/Release/cc_perftests`
 * some `> ./out/Release/cc_perftests --gtest_filter="LayerTreeHostPerfTestJsonReader.*"`
 * test list
```
src(master)> ./out/Release/cc_perftests --gtest_list_tests
PictureLayerTilingPerfTest.
  Invalidate
  UpdateTilePriorities\
...
```

* others
 * do like above.

## compare
* load file:///[chromium]/src/tools/perf/results.html

# Android test
* unittest
```
> build/android/test_runner.py gtest -s content_browsertests --gtest_filter
WebRtcBrowserTest*
> build/android/test_runner.py gtest -s gl_tests --verbose --release --gtest_filter *GLCopyTextureCHROMIUMTests*
```
* telemetry
```
./content/test/gpu/run_gpu_integration_test.py pixel --browser=android-chromium --test-filter OffscreenCanvasWebGLDefault
./content/test/gpu/run_gpu_integration_test.py pixel --browser=android-content-shell --test-filter OffscreenCanvasWebGLDefault
```

# ChromeOS test
* [Running Telemetry on Chrome OS](http://www.chromium.org/developers/telemetry/running-telemetry-on-chrome-os)
```
tools/perf/run_benchmark --browser=cros-chrome --extra-browser-args="--proxy-auto-detect --enable-native-gpu-memory-buffers --enable-zero-copy --disable-gpu-rasterization" --remote=10.7.200.78 smoothness.tough_texture_upload_cases --results-label="base" --story-filter=background_color_animation.html

tools/perf/run_benchmark --browser=cros-chrome smoothness.top_25_smooth --extra-browser-args="--proxy-auto-detect --enable-native-gpu-memory-buffers --enable-zero-copy --disable-gpu-rasterization" --remote=10.7.200.78 --also-run-disabled-tests
```

# Reference
* [AndroidTestInstructions](https://code.google.com/p/chromium/wiki/AndroidTestInstructions)
* [Telemetry: Run Benchmarks Locally](http://www.chromium.org/developers/telemetry/run_locally)
* [Layout Test](https://sites.google.com/a/chromium.org/dev/developers/testing/webkit-layout-tests)
* [Chrome Performance Dashboard](https://chromeperf.appspot.com/)
* [Smoothness test overview](https://sites.google.com/a/chromium.org/dev/developers/design-documents/rendering-benchmarks)