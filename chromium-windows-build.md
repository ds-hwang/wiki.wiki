* build script
```
gn gen out\Default "--args=is_debug=false is_component_build=true dcheck_always_on=true enable_nacl=false proprietary_codecs=true ffmpeg_branding=""Chrome"" google_api_key=""AIzaSyA5e9zattCKXLYeexFbGWugrqnGyojfBMY"" google_default_client_id=""114773808763.apps.googleusercontent.com"" google_default_client_secret=""x33J6xTmMzNpnoLdTFEg4Rx1"""
ninja -C out\Default chrome
```