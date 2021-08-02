https://kosmi.io/ is a site that allows you to create chat rooms where you can watch stuff together with your friends. It is indeed possible to use this to safely share a dizqueTV stream. However, there are some requirements:

* A public web server that can serve your files through https .
* ffmpeg installed in that server (or a host that can write files that can be then accessed by said web server.

**Step 1 : Generating a HLS stream from a channel**

```
ffmpeg -f concat -safe 0 -i http://192.168.0.10:8000/playlist?channel=14  -f hls my-folder/my-channel.m3u8
```
* Replace 14 with your channel's number
* my-folder is some folder that's used by your web server.
* You'd likely also want to enable normalization and change the codecs in ffmpeg tab to something like libxh264 and ac3 so that the stream works in a web browser.

**Step 2 : Testing your stream.**

Since your ffmpeg is now generating the m3u8 file and tons of .ts files in your folder, you should be able to use the stream url `https://my-web-server/my-folder/my-channel.m3u8` in VLc or MPV

**Step 3: Use that url in kosmi.io**

It should (hopefully) work now.


**Notes**

* Make sure to stop the HLS stream when your friends are done watching. (press control + C)
* You'll have to run the ffmpeg command whenever you want to do this.
* There are plans to add a HLS endpoint to dizqueTV soon, but I would still recommend running ffmpeg outside of dizquetv and using those files in the web server to access the stream, because it won't require you to share the dizquetv port (keep in mind that at the moment it is simply NOT safe to expose dizquetv's port to the outside world).





