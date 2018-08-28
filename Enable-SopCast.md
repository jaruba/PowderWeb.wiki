In order to play `sop://` links in Powder Web, you will first need to have SopCast installed.

### OSX

On OSX, SopCast is installed through Powder Web after adding a `sop://` link to the application.

### Linux

To install SopCast on linux, use these commands:

```
sudo add-apt-repository ppa:linuxthebest.net/sopcast
sudo apt update
sudo apt install sopcast-player
```

Then add a `sop://` link to Powder Web.

### Windows

Install SopCast normally from their [Official Website](http://www.sopcast.com/download/win.html), it is highly recommended that you **do not** install it in `Program Files` or `Program Files (x86)`. The reason for this is that if you do install it in Program Files, Powder Web cannot have access to SopCast's files and thus lead to a bad user experience (both SopCast and Powder Web will start playback of the link instead of just Powder Web).

After installing, simply add a `sop://` link to Powder Web.

Unfortunately for Windows users, the SopCast feature on Windows has a bad user experience, SopCast will need to be ran every time a `sop://` link is started, thus opening SopCast's window too. We are although constantly working on improving this user experience.