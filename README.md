# Ender3 office printer with Klipper
Name: keith

### Slicing

People online recommend using the [Orca](https://orca-slicer.com) slicer for obtaining printable gcode. 

The best printing results are obtained with the default E3V3 settings.
These may be configured manually, or (I think) you can chose the correct printer from the wizard in the slicer app.
The settings are also in `orca_presets_that_work_ok`, if you want to import them.

Printer control is possible through the touch screen or web UI. If using the web gui (required for adding new gcode files etc),
an active ssh connection to the raspberry pi host is required:

### Connecting to the printer

Add the following to your ssh config file
```ssh
Host uio
    Hostname login.uio.no
    User [UIO_USER]
    IdentityFile ~/.ssh/[UIO_KEY_NAME]
    IdentitiesOnly yes
    ForwardAgent yes
    AddKeysToAgent yes

Host xinzhao
    Hostname xinzhao.ifi.uio.no
    User [UIO_USER]
    ProxyJump uio

Host office-printer
    Hostname klipper.labnet
    User superuser
    ProxyJump xinzhao  # Routes through xinzhao (on both labnet and public network)
    LocalForward 7125 localhost:7125  # Moonraker API
    LocalForward 8080 localhost:80    # Mainsail web interface (nginx)
```

After connecting using `ssh office-printer` and typing the password, you may print from the web gui at [http://localhost:8080](http://localhost:8080)

## Printer firmware and host software

### [Klipper](https://github.com/Klipper3d/klipper) ([Docs](https://www.klipper3d.org))
Firmware for controlling 3d-printers.

### [Moonraker](https://github.com/Arksine/moonraker) ([Docs](https://moonraker.readthedocs.io/en/latest/))
Lets applications interact with Klipper.

### [Mainsail](https://github.com/mainsail-crew/mainsail) ([Docs](https://docs.mainsail.xyz/setup/getting-started))
Web UI.

### [KlipperScreen](https://github.com/KlipperScreen/KlipperScreen) ([Docs](https://klipperscreen.github.io/KlipperScreen/))
Touchscreen GUI.

### [kiauh](https://github.com/dw-0/kiauh?tab=readme-ov-file)
Provides a super nice software for installing all the software above. Follow
their instructions for installing both their software and all other software
required for running a Klipper based system on an RPi host.

## Hardware

#### Host (computer connected to the printer:
- RPi5.

#### Printer:
- Ender3 V3 SE (note: old motherboard, see `klipper-flash-instructions.md` for instructions on flashing Klipper firmware on this printer).

#### Touchscreen
- Since the Ender3 screen cannot be used with the setup, a RPi 5" screen is used.

## Adjusting z-offset (has to be done after flashing/new setup)
Using the Mainsail console:
```bash
> G28 (will home all axes)
> PROBE_CALIBRATE (starts a calibration "wizard")
```
Adjust by pressing the +/- buttons according to the [paper test](https://www.klipper3d.org/Bed_Level.html#the-paper-test).
```bash
> ACCEPT
> SAVE_CONFIG
```
