Here you find a collection of useful tips and tricks for your photobooth.

## Start photobooth directly (instead of showing welcome/settings screen)

To start the photobooth directly (i.e., such that it is ready to use) instead of showing the welcome screen first, simply add `--run` to your start command, for example:
```bash
/home/pi/photobooth/.venv/bin/python -m photobooth --run
```

## Autostart application on Raspberry Pi

To make the photobooth to run automatically when booting your Raspberry Pi, you can use the provided [`autostart.sh`](https://github.com/reuterbal/photobooth/blob/master/autostart.sh) script.

If you installed the photobooth in folder `/home/pi/photobooth`, simply add the following line to the file `/home/pi/.config/lxsession/LXDE-pi/autostart` to activate the autostart:
```bash
@/home/pi/photobooth/autostart.sh
```
This will automatically run the application when booting the system. 

You can combine this with the direct startup explained above by adding `--run` in `autostart.sh`.

## Add logo/text to final image

If you want to add a logo/text to the final image (e.g., names and wedding date) simply create a background image with the relevant data. This gives you all the freedom in selecting different fonts, adding pictures etc.

Additionally, you can omit the last picture (e.g., when using a 2x2 layout, this will create a final picture consisting of 3 shots with the bottom right corner empty) to have plenty of space to add names and dates large enough to read.