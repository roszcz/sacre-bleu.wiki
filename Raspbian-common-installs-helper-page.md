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

### [Install](https://github.com/PanTomaszRoszczynialski/Sacre-Bleu/wiki/OpenCV-install-guide) OpenCV

### Install [Matplotlib](https://github.com/PanTomaszRoszczynialski/Sacre-Bleu/wiki/Matplotlib-install-guide)

### Facebook sdk

1. `git clone git@github.com:PanTomaszRoszczynialski/facebook-sdk.git`
2. `sudo python setup.py install`

### Facebook tokens:
1. Go to https://developers.facebook.com/tools/explorer/

### Youtube
1. `pip install --upgrade google-api-python-client`

### Timezone
1. `sudo cp /etc/localtime /etc/localtime.bkp`
2. `sudo rm /etc/localtime`
3. `sudo ln -s /usr/share/zoneinfo/Europe/Warsaw /etc/localtime`
Reboot

### Crontab
1. `sudo update-alternatives --config editor` : select vim as default editor
 23 # wifi diagnostics and statistics
 24 * * * * * /home/yo/.bashcripts/wifireconnect.sh >> /home/yo/.log/cronlog.log 2>&1
 25
 26 # sacrebleu take photos
 27 * 5-20 * * * cd /home/yo/Kody/python/sacrebleu && ./postphoto.py >> /home/yo/.log/cronlog.log 2>&1
 28
 29 # sacrebleu calculate, render and post
 30 * 5-20 * * * cd /home/yo/Kody/python/sacrebleu && ./dailycron.py >> /home/yo/.log/cronlog.log 2>&1
