## Welcome to the Sacre-Bleu wiki! 

## TODO: 
- [ ] [OpenCV and Python K-Means Color Clustering](http://www.pyimagesearch.com/2014/05/26/opencv-python-k-means-color-clustering/)
- Youtube:
  - [x] ffmpeg ? HD ? 
    - [Install ffmpeg on RPI](http://www.jeffreythompson.org/blog/2014/11/13/installing-ffmpeg-for-raspberry-pi/)
  - [x] youtube API
    - [How to youtube api](https://developers.google.com/youtube/v3/guides/uploading_a_video)

            python upload_video.py --file="out2.mpg" --title="pretty time lapse wow" --privacyStatus="unlisted" --noauth_local_webserver
 
### Here are some useful notes:

- [Basic ffmpeg usage](https://trac.ffmpeg.org/wiki/Create%20a%20video%20slideshow%20from%20images)
- Use [scale filter](https://ffmpeg.org/ffmpeg-filters.html#scale) to change resolution.

- To use matplotlib without running the x server (pi cli haxor style) do:
    
         import matplotlib as mpl
         mpl.use('Agg')
         import matplotlib.pyplot as plt

         fig = plt.figure()
         ax = fig.add_subplot(111)
         ax.plot(range(10))
         fig.savefig('temp.png')
    

- [Facebook tokens & python](http://nodotcom.org/python-facebook-tutorial.html), publish_pages permission is neeeded as well, not mentioned on this page

- [Virtualenv basic tips](http://docs.python-guide.org/en/latest/dev/virtualenvs/)

- Tmux cheatsheats: [uno](https://gist.github.com/andreyvit/2921703) & [dos](https://gist.github.com/MohamedAlaa/2961058)

- [Facebook-SDK](http://facebook-sdk.readthedocs.org/en/latest/index.html) api reference
  - Add album: `api.put_object(parent_object='me', connection_name='albums', message='description', name='album name')` -- returns dict with album id
  - Add photo to album: `api.put_photo(image=img, album_path = id " + "/photos")` works alright, but in `facebook.GraphAPI` instantiation You have to specify version (2.4 worked here)

- [Autoreload modules](http://stackoverflow.com/a/13961334/3781292) inside ipython

- Place Humor-Sans.ttf in the `$HOME/.fonts` directory, `rm ~/.cache/matplotlib/fontList.*`