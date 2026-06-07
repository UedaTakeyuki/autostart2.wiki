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
## 1. Change options from default value
If the makeunitfile script finds the ***replaceoptions.sh*** file in the same directory, makeunitfile reads it with the **source command** and changes the values of option ​​in the unit file from the defaults.

Example:

```
Restart=no
```

```
ExecStart=${TARGET_DIR}/cl
```

The ```${TARGET_DIR}``` mentioned above is a [Pre-defined shell variable](#3-pre-defined-shell-variable) I'll explain in a later section.

# 2 Add running options to ```ExecStart```
If the file ExeOptions.txt is found, its content will be appended to ExecStart as runtime arguments.

Example:

In the ```/home/ueda/github/pocketbase``` folder with ```ExeOptions.txt``` file as follows:

```
serve
```

The ExecStart line is generated like as follows:

```
ExecStart=/home/ueda/github/pocketbase/pocketbase serve
```


# 3. Add options to each section.
If the makeunitfile script finds the following script file in the same directory, makeunitfile executes it and adds these outputs to each section of the unit file.

- script files
  - add_to_unit_section.sh:  
    Add outputs to the [unit] section.
  - add_to_service_section.sh:  
    Add outputs to the [service] section.
  - ./set_default_install.sh:  
    Add outputs to the [install] section.

Example: [add_to_service_section.sh](https://github.com/UedaTakeyuki/autostart2/blob/main/add_to_service_section.sh)
```
#!/bin/bash
cat << EOS
User=pi
Environment=DISPLAY=:0

EOS
```

Created unit file will be like as follow:

```
[Unit]
Description=Simple Unit file for autostart2.
After=rc-local.service

[Service]
WorkingDirectory=/home/pi/github/autostart2
ExecStart=autostart2
Restart=always
RestartSec=30
Type=simple
PIDFile=/var/run/autostart2.pid

User=pi
Environment=DISPLAY=:0

[Install]
WantedBy=multi-user.target
```

# 4. Pre-defined shell variable.
There are **Pre-defined shell variables*** which is available in both ```1. Change options from default value``` script and ```2. Add options to each section``` script as follows:

- TARGET_DIR:  
  The full path of the folder that contains service.
- CMD:  
  The command name that the autostart guessed.
- UNITFILE:  
  The full path of creating unit file.