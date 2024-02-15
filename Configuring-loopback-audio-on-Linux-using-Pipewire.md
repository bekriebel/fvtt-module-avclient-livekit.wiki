## Overview

In the **Audio Music Mode** use case, it is usually necessary to redirect sound from an audio sink to an audio source. This allows a music playback application to specify a Loopback device for output and a browser connected to FoundryVTT can specify the Loopback source for capture music and stream to the livekit server.

## Configure loopback support

Create an audio loopback systemd user service file in `~/.config/systemd/user/audio-loopback.service` with the following contents
```
[Unit]
Description=Audio loopback
After=pipewire.service

[Service]
Type=simple
Restart=on-failure
ExecStart=pw-loopback -n Loopback -m '[FL FR]' --capture-props='media.class=Audio/Sink node.name=loopback-sink' --playback-props='media.class=Audio/Source node.name=loopback-source'

[Install]
WantedBy=default.target
```

Enable and start the loopback devices:
```
$ systemctl enable --user audio-loopback
$ systemctl start --user audio-loopback
```
The audio loopback service will start automatically on future logins.

## Redirecting audio with Loopback

In FoundryVTT AVClient settings, configure the **Loopback** device as the **Audio Capture Device**

![image](https://github.com/bekriebel/fvtt-module-avclient-livekit/assets/71271408/7e154071-22ac-4df7-aa90-fd112da54350)

Start `pavucontrol`. For each application that should stream music to FoundryVTT, select the **Loopback** device. The following example has both Firefox (YouTube) and Syrinscape configured to redirect into the FoundryVTT AVClient capturing from **Loopback**.

![image](https://github.com/bekriebel/fvtt-module-avclient-livekit/assets/71271408/3a9d0403-3e8c-4f8e-8adf-f39fe33a358f)
