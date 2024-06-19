# in Default

Contents of the autostart2.service file generated when executed in the folder /home/pi/github/autostart2.

```
[Unit]
Description=Simple Unit file for autostart2.
After=rc-local.service

[Service]
WorkingDirectory=/home/pi/github/autostart2
ExecStart=/home/pi/github/autostart2/autostart2
Restart=always
RestartSec=30
Type=simple
PIDFile=/var/run/autostart2.pid

[Install]
WantedBy=multi-user.target
```