## Packages
```
opkg install gstreamer1
opkg install gstreamer1-utils
opkg install gst1-plugins-base
opkg install gst1-plugins-good
opkg install gst1-plugins-ugly
```

## Play mp3
```
 gst-launch-1.0 filesrc location=/Media/SD-P1/december.mp3 ! mad ! alsasink
```

If you have more than one sound ouputs, try:

```
gst-launch-1.0 filesrc location=/Media/SD-P1/december.mp3 ! mad ! alsasink device=plughw:1,0
```