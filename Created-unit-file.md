# In Default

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

# How to customize
## 1. Change options
If the makeunitfile script finds the ***replaceoptions.sh*** file in the same directory, makeunitfile reads it with the **source command** and changes the values of option ​​in the unit file from the defaults.

- Example:

```
Restart=no
```