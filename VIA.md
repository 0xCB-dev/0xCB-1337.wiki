# VIA Configuration

VIA is a great way to graphically configure your keyboard without going through the hassle of configuring build environments and poking around in the code.

## Install VIA

To use VIA, first [download and install](https://caniusevia.com/) the configuration software, and then plug in your keyboard. It should detect the board and show it in VIA.

## Configure Keys

From within VIA, you can easily configure keys as required. It allows not only the typical keys found on your keyboard, but media keys, macros, layer shifting to enable different functions per key, and even keys to control the Backlight and the RGB. It does not allow you to configure the rotary encoder behavior.

## Configure Encoder

By default, the encoder on layer 0 is volume up/down.

Unfortunately, due to limitations in VIA the encoder is not visible or configurable (the encoder part - the switch acts just like a normal switch). The best workaround at this time is to build your own keymap with the encoder functions altered to suit your use case, flash this onto the board, and then configure the remainder of the keys in VIA. This can be done by following the below instructions:

- Follow the QMK [getting started guide](https://docs.qmk.fm/#/newbs_getting_started) to install the toolchain and configure your build environment.
- Open the `qmk_firmware/keyboards/0xcb/1227/keymaps/via/keymap.c` file in your preferred text editor.
- Locate the function `encoder_update_user`, and update the keycodes in `tap_code(KC_xxx)` to one from the [keycodes list](https://docs.qmk.fm/#/keycodes?id=basic-keycodes). If you use keycode not on the basic list, you may need to replace `tap_code` with `tap_code16`. You can also add a function like `backlight_increase()` instead of tap_code.
- With the changes made, save your new keymap, build, and flash the keymap to 1337 with `make 0xcb/1337:via:flash` run from the `qmk_firmware` directory.
- You should now see the encoders functioning as desired, and you can configure the remainder or your keyboard using VIA.

