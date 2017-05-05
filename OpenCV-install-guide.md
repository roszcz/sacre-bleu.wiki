[pyimage search](http://www.pyimagesearch.com/2015/02/23/install-opencv-and-python-on-your-raspberry-pi-2-and-b/),
[offical docs](http://docs.opencv.org/doc/tutorials/introduction/linux_install/linux_install.html)

1. `cd git`
2. `git clone https://github.com/Itseez/opencv.git`
3. `sudo apt-get install build-essential` (already installed)
4. `sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev`
5. `sudo apt-get install libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev libv4l-dev` [optional]
6. `sudo apt-get install libatlas-base-dev`
6a. `sudo apt update && sudo apt install ffmpeg libav-tools x264 x265`
7. `git checkout 2.4.11`, `mkdir build && cd build`

8a. Ubuntu without ffmpeg 

`cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D BUILD_NEW_PYTHON_SUPPORT=ON -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON  -D BUILD_EXAMPLES=ON -D WITH_FFMPEG=OFF ..`

8. Rasbpian with ffmpeg

`cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D BUILD_NEW_PYTHON_SUPPORT=ON -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON  -D BUILD_EXAMPLES=ON ..`
9. `make` 3 hours
    - `sudo make install`
    - `sudo ldconfig`