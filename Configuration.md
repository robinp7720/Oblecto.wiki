Oblecto looks for config files in multiple places each with different priorities.
From lowest to highest priority:
1. Default config
2. userConfig.json
3. /etc/oblecto/config.json
4. $HOME/.oblecto.json

It is recommended to use ```/etc/oblecto/config.json``` if you intend to run Oblecto as a service. All paths defined within the config are relative to the installation folder. It is recommended to use absolute paths for library definitions.

After the configuration file has been created and edited, run ```oblecto init``` to setup the required databases and tables for Oblecto. After this, the Oblecto server can be started.

## Default config
```
{
    'ffmpeg': {
        'pathFFmpeg': '/usr/bin/ffmpeg',
        'pathFFprobe': '/usr/bin/ffprobe'
    },
    'indexer': {
        'runAtBoot': false
    },
    'cleaner': {
        'runAtBoot': false
    },
    'mdns': {
        'enable': false
    },
    'queue': {
        'concurrency': 1
    },
    'tvdb': {
        'key': '4908EBCEE2556E3D'
    },
    'assets': {
        'storeWithFile': false,
        'episodeBannerLocation': 'assets/episodeBanners/',
        'showPosterLocation': 'assets/showPosters/',
        'moviePosterLocation': 'assets/moviePosters/',
        'movieFanartLocation': 'assets/movieFanart/'
    },
    'themoviedb': {
        'key': 'b06b4917705eeed4e4b273d4c90fe158'
    },
    'mysql': {
        'host': 'localhost',
        'username': 'root',
        'password': 'root',
        'database': 'Oblecto'
    },
    'server': {
        'port': 8080
    },
    'tvshows': {
        'doReIndex': false,
        'directories': [
            {
                'path': '/mnt/SMB/TV Shows/'
            }
        ]
    },
    'movies': {
        'directories': [
            {
                'path': '/mnt/SMB/Movies/'
            },
            {
                'path': '/mnt/media/Movies/'
            }
        ]
    },
    'authentication': {
        'secret': 'secret',
        'saltRounds': 10
    },
    'tracker': {
        'interval': 10
    },
    'transcoding': {
        'doRealTime': true,
        'iso': 'mp4'
    },
    'web': {
        'enabled': true
    }
}
```