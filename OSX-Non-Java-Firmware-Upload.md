# OSX Non-Java Firmware Upload

*Difficulty: Intermediate*

The ESPixelStick package provides a ZIP file which includes a Java tool,
`ESPSFlashTool.jar`, which is meant to handle programming the initial
configuration (WiFi network details, etc.) and flashing the whole package to
the Wemos D1 Mini.

There are quite a number of security hoops to jump through even on MacOSX
Catalina, least of which is installing Java.

Catalina (OSX 10.15) and Big Sur (OSX 11) now include the CH340 chip drivers
that are used by a number of Arduino compatible boards, including the provided
Wemos D1 mini, to provide USB connectivity, there is no need to install any
driver packages, and we can just proceed with the upload.

If you are minimally proficient in using the command-line, you can flash the
device with no additional tools.

Once you modify `spiffs/config.json` (not covered here), open **Terminal** and
change to the directory where the extracted files are, in this example, we
have extracted the files after we downloaded them.

```bash
❯ cd Downloads/ESPixelStick_Firmware-3.2/
```

## Permit the executables

Apple, by default, prevents unknown (downloaded command-line applications that
are not signed) applications from running.  So we have to permit `mkspiffs`
to run.

Use `sudo` to remove the *quarantine* flag on `mkspiffs` and then the
*execute* permission.

For this process, you will need to enter your user account password.

```bash
❯ sudo xattr -d com.apple.quarantine /bin/macos/esp8266/mkspiffs
Password:
❯ chmod +x ./bin/macos/esp8266/mkspiffs
```

## Build the filesystem

Now that `mkspiffs` can run, we can use it to build our filesystem which
includes our previously modified `config.json` and the webpages to configure
the device.

```bash
❯ ./bin/macos/esp8266/mkspiffs -c spiffs/ -p 256 -b 4096 -s 131072 firmware/spiffs.bin
/config.json
/www/esps.css.gz
/www/esps.js.gz
/www/index.html.gz
```

## Upload the firmware

Catalina and Big Sur now include the CH340 chip drivers that are used by a
number of Arduino compatible boards, including the provided Wemos D1 mini, to
provide USB connectivity, there is no need to install any driver packages, and
we can just proceed with the upload.

```bash
❯ python bin/esptool/esptool.py -p /dev/tty.usbserial-1410 write_flash \
    0x000000 firmware/pixel-3.2-1m_128k.bin \
    0xDB000 firmware/spiffs.bin
```
