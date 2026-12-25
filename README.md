# SM8250 display

Qualcomm's display code for phones with a Snapdragon 865 or 870, with two fixes. We use it for the POCO F3 (alioth). It reserves memory for pictures (gralloc), combines the layers of the screen and sends the result to the panel (composer).

[Build guide](https://github.com/PocoF3Releases) · [Telegram](https://t.me/PocoF3_Updates)

## What is different here

- **Xiaomi's camera driver finds the display service it was built for.** The camera files ask for version 1.9 of `IDisplayConfig`, but the composer only offered 2.0. It now offers both, and 1.9 passes its calls on to the same code. Without it, the camera cannot tell the display that it has started, which is used to manage memory bandwidth.
- **Unknown picture formats are refused cleanly.** When an app asks whether a newer format is supported, the answer is now a plain no. Before, the graphics library was asked to lay out a format it does not know, and the question itself could end in an error.
- **Bad sizes and failed requests are caught.** Picture sizes that do not fit are refused instead of cut off, and memory is given back when a request fails halfway (`gr_buf_mgr.cpp`).

No new picture formats are added, and the formats that worked before stay the same.

## Use it

Evolution X already has a checkout at this path. Switch it to our branch after syncing:

```sh
cd hardware/qcom-caf/sm8250/display
git fetch https://github.com/PocoF3Releases/hardware_qcom-caf_sm8250_display aosp-17
git checkout FETCH_HEAD
```

Full steps: [organization page](https://github.com/PocoF3Releases).

## Notes for porting

The old service is in `composer/legacy_display_config.cpp` and is declared in the composer's own VINTF files. A device tree does not have to declare it again. It helps if your vendor files link to `vendor.display.config@1.x`. Phones other than the POCO F3 are not tested.

## Credits

Based on [LineageOS/android_hardware_qcom_display](https://github.com/LineageOS/android_hardware_qcom_display), which comes from Qualcomm and The Linux Foundation. Files are under BSD-style licenses or the Apache License 2.0; see the header of each file.
