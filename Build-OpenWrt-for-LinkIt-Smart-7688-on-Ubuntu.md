## Steps
1. Install prerequisite packages

    ```sudo apt-get install git g++ libncurses5-dev subversion libssl-dev gawk libxml-parser-perl```

2. Download OpenWrt source code

    ```git clone git://git.openwrt.org/15.05/openwrt.git```

3. Create a configuration file - feeds.conf based on the default template file - feeds.conf.default

    ```
    cd openwrt
    cp feeds.conf.default feeds.conf
    echo src-git linkit https://github.com/MediaTek-Labs/linkit-smart-7688-feed.git >> feeds.conf
    ```

4. Update feeds and install all packages

    ```
    ./scripts/feeds update
    ./scripts/feeds install –a
    ```

5. Customize a kernel configuration file for LinkIt Smart 7688

   ```make menuconfig```

   Select Target System - Ralink RT288x/RT3xxx, Subtarget - MT7688 based boards and Target Profile - LinkIt 7688

6. make

    ```make -j8 V=s```

## Bugs
1. if failed to build libmraa - `node_modules/mraa/*`, comment the line of `feeds/packages/libs/libmraa/Makefile`
2. if failed to build libupm - `swig has no such option: -javascript, -node`, it's cmake found the wrong swig, remove `swig2.0` from `staging_dir/host/share/cmake-2.8/Modules/FindSWIG.cmake`
3. if failed to fetch ca-certificates-*, manually download ca-certificates-* and put it into `dl` directory
