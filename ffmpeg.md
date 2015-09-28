### H264 SUPPORT

1. `git clone git://git.videolan.org/x264`
2. `cd x264`
3. `./configure --host=arm-unknown-linux-gnueabi --enable-static --disable-opencl`
4. `make`
5. `sudo make install` 

### FFMpeg

1. `git clone git://source.ffmpeg.org/ffmpeg.git`
2. `cd ffmpeg`
3. `sudo ./configure --arch=armel --target-os=linux --enable-gpl --enable-libx264 --enable-nonfree`
4. `make`
5. `sudo make install`