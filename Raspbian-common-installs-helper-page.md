### This is for 2015-05-05-raspbian-wheezy.img on Toshiba 16GB micro SD HC I 'shock proof' my ass

1. Run `sudo raspi-config` as asked. Change password, expand file system to full SD card capacity. Reboot.
2. Add new user: `sudo adduser yo`, make him super `sudo visudo`. Login yo.
3. `sudo apt-get update` `sudo apt-get upgrade`. Reboot.
4. Create ssh-key `ssh-keygen -t rsa -b 4096 -C "roszcz@gmail.com"`. 
    * Run agent: `eval $(ssh-agent -s)`, 
    * add identity `ssh-add ~/.ssh/id_rsa`
5. Clone dotfiles `git clone git@github.com:PanTomaszRoszczynialski/dotfiles.git .dotfiles`
    * do `submodule init` and `submodule update` to clone all plugins
    * `ln -s .dotfiles/gitconfig .gitconfig` link gitconfig, then ignore
6. In `/etc/apt/sources.list` change to:
    * `deb http://archive.raspbian.org/raspbian wheezy main contrib non-free`
    * `deb-src http://archive.raspbian.org/raspbian wheezy main contrib non-free`

7. `sudo apt-get install vim` 
8. Clone sacrebleu to see if vim is working properly.
9. Install tmux `sudo apt-get install tmux`
    - `ln -s .dotfiles/tmux.conf .tmux.conf` 
10. `sudo apt-get install ipython python-pip python-dev`. `sudo pip install -U pip`.
11. `sudo pip install -U numpy`, upgrade to 1.9.3. `sudo apt-get install python-scipy' - gets 0.1
    - `sudo apt-get install liblapack-dev gfortran` some scientific dependency
    - `sudo pip install -U scipy` - get 0.16 (about 2 hours)
12. `sudo usermod -a -G video yo` (add yo to video group, or get __* failed to open vchiq instance__), Reboot.

### OpenCV
[pyimage search](http://www.pyimagesearch.com/2015/02/23/install-opencv-and-python-on-your-raspberry-pi-2-and-b/),
[offical docs](http://docs.opencv.org/doc/tutorials/introduction/linux_install/linux_install.html)

1. `cd git`
2. `git clone https://github.com/Itseez/opencv.git`
3. `sudo apt-get install build-essential` (already installed)
4. `sudo apt-get install cmake git libgtk2.0-dev pkg-config libavcodec-dev libavformat-dev libswscale-dev`
5. `sudo apt-get install libjpeg-dev libpng-dev libtiff-dev libjasper-dev libdc1394-22-dev libv4l-dev` [optional]
6. `sudo apt-get install libatlas-base-dev`
7. `git checkout 2.4.11`, `mkdir build && cd build`
8. `cmake -D CMAKE_BUILD_TYPE=RELEASE -D CMAKE_INSTALL_PREFIX=/usr/local -D BUILD_NEW_PYTHON_SUPPORT=ON -D INSTALL_C_EXAMPLES=ON -D INSTALL_PYTHON_EXAMPLES=ON  -D BUILD_EXAMPLES=ON ..`
9. `make` 3 hours
    - `sudo make install`
    - `sudo ldconfig`

### Matplotlib
1. clone matplotlib to git directory
2. `sudo pip install -U setuptools` (requirements)
3. `sudo apt-get build-dep python-matplotlib` (more dependencies)
4. `sudo apt-get install python-matplotlib` this get 1.4.3
5. `sudo pip install six` - another forgotten dependency...