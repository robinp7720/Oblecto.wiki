## Archlinux
```
pacman -S ffmpeg avahi nodejs npm
```

## Fedora
```
dnf install ffmpeg avahi-compat-libdns_sd-devel nodejs
```

## FreeNAS
To install Oblecto onto FreeNAS, some dependencies must be installed from the ports collection
```
cd /usr/ports/multimedia/ffmpeg
make install clean
```

When installing ffmpeg, be sure to enable ```LAME``` support if you wish to make use of remuxing and transcoding. The pre-built package available through the ```pkg``` utility does not provide LAME support. LAME is required for the mp3 codec which is the default audio codec used within Oblecto.

Install the other dependencies through pkg using:
```
pkg install node10 npm-node10 avahi avahi-libdns
```