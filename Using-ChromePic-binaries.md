### For linux 
These instructions have been tested on Ubuntu 14.04.5 LTS.

1. Download the [binary](https://github.com/chromepic/chromepic-browser/blob/master/bin/chromepic_binary_ubuntu.tar.gz)
2. Extract the files
3. Add this line to your `.bashrc` file:
    `export CHROME_DEVEL_SANDBOX=/[path to downloaded files]/chrome-devel-sandbox`
4. Run ChromePic: `./chrome`
5. ChromePic captures screenshots, DOM snapshots and data about user input events:
    * Screenshots are output in `~/snapshots` directory. This directory is created if it doesn't exist.
    * DOM snapshots are output in `~/dom_snapshots` directory. This directory is created if it doesn't exist.
    * The user input event data along with other logs are printed to `stdout`.

### For Android

1. Download and install the [ChromePic APK](https://github.com/chromepic/chromepic-browser/blob/master/bin/chromepic_android.apk) on an Android device.
2. ChromePic stores captured screenshots and DOM snapshots in `snapshots` and `dom_snapshots` directories. These will be created in the `Download` directory of your device storage.