## How to run VLC with no gui?
Run this command inside yewtube `set vlc_dummy_interface true`. To revert this setting run, `set vlc_dummy_interface false`
<br><br>
![image](https://user-images.githubusercontent.com/46928648/147875552-95983943-c117-4ba6-b351-8a9da5e02f4c.png)


## How to use yewtube over tor?
NOTE: Use this feature at your own risk. In case of any kind of damage we will not be responsible.

1. Install `tor command-line utility` and [torsocks](https://github.com/dgoulet/torsocks).
2. Start / Enable `tor.service`.
3. Run _yewtube_ using `torsocks yt` 
4. Check **status** using `help tor` inside _yewtube_.
5. Don't use `vlc`. Instead use `mpv` or `mplayer`.


