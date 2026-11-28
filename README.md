# PiStorm

![logo](media/pistorm_banner.jpg)

# Join us on Discord or on Libera Chat IRC #PiStorm

* There's a Discord server dedicated to PiStorm discussion and development, which you can join through this handy invite link: https://discord.com/invite/j6rPtzxaNW
* There are also IRC channels on the Libera IRC network (irc.libera.chat):
  * `#PiStorm`, bridged with the `#general` channel on Discord, `#PiStorm-hardware` which is bridged with `#hardware`, `#PiStorm-firmware`, bridged with `#firmware`,
  * `#PiStorm-Amiga` bridged with `#software-amiga`, `#PiStorm-pi`, brigded with `#software-pi` and `#PiStorm-chat`, bridged with `#ot-and-chitchat`.

* **IMPORTANT NOTE: Selling blank or complete PCBs or derivatives on eBay or elsewhere for excessive profit is frowned upon and may lead to forthcoming related projects being closed source.**
* Even with the current global chip shortage (October 2021), components are not **so** expensive that you should pay up to a hundred dollars or Euros for a board.
* The PiStorm is not a project for making money, it is meant to be an affordable way to replace and extend the functionality of EOL Motorola 68000 processors and have fun in the process.
* This is not meant to discourage you from making PiStorm boards for others to enjoy, but for instance selling the product as a commercial item and then pawning off support to the community if something doesn't work is absolutely not good™.

# Project information

* The PiStorm itself is an adapter board intended to be paired with a Raspberry Pi Model 3A+. It goes in the DIP socket on and acts in place of the CPU, but functionality can be extended beyond simple CPU emulation.
* Hardware files are available in `PiStorm_RevB_EPM240_74LVC16373.zip`, but they may be out of date. Joining the Discord and checking for the latest revision/BoM for the PiStorm adapter board is recommended. Please note that just because it says "RevB_EPM240" does _NOT_ mean that all Rev B boards are EPM240s.
  * ~~Please note that the `EPM240` and `EPM570` used on the PiStorm board must be an Altera **MAX II** CPLD. There are currently some speed grade issues with the newer **MAX V** counterparts that prevent them from functioning as a replacement.~~
  * There is now an experimental bitstream available for the **MAX V** EPM240 part that can be flashed using the `flash.sh` script, but please note that this is not yet thoroughly tested and since not all silicon is created equal and this firmware requires overclocking the CPLD itself, it may not or may not work properly. Testing is currently underway.

* While the PiStorm should work with any DIP socket 16-bit 68000-powered system, the FC lines are currently not properly handled and no guarantees can be made for it working on anything except an Amiga 500, 500+, 1000 and 2000. It does work to some extend in a CDTV, but the lack of bus arbitration signal handling in the CPLD firmware will mean that the CD-ROM drive either does not work at all, or only works sporadically when the timing stars align.
* General Performance with the current use of Musashi as the 68k CPU emulator is somewhere around a 100-125MHz 68030.
* The intended Raspberry Pi model to use with the PiStorm is Model 3A+. 3B+ works, but due to component clearance issues it will not fit unless the Pi itself is modified (USB ports replaced) or a GPIO spacer/relocator is installed.
* **Raspberry Pi Zero2 and Raspberry Pi Model 3a+ work out of the box**, the Raspberry Pi Zero and Model 2/4 **cannot** currently be used with the PiStorm. While support for other Raspberry Pi models is planned with an updated CPLD firmware, there is no ETA for this.
* While the BOM lists an `EPM570T100C5N` as the CPLD that should be used, you can substitute it with for instance an `EPM240T100C5N` or equivalent, but there are some things worth knowing.
  * The **T100** part of the component name is important, as this signifies the number of pins, make sure this is in the part name of the model you substitute the original one with.
  * The number 5 in C**5**N is the speed grade of the CPLD. 5 is slower than 4 or 3, and while 4 works with the current bit stream (June 2, 2021), it cannot be guaranteed to work with upcoming CPLD bit streams, so please stick to speed grade 5 for the time being.
  * The letter C in **C**5N denotes "Consumer" grade CPLD. They are available in "I" and "A" variants as well, denoting "Industrial" and "Automotive". The only difference here is the operating temperature range for the component.
  * The letter N in C5**N** signifies that the device is RoHS compliant. If you do not require an RoHS compliant device for your board, the one with no N can also be used.
  * While the **GT** variant of the EPM240 (for instance `EPM240GT100I5N`) does work, this requires some changes to the components you populate the board with, please inquire on Discord or IRC for detailed information.

# Amiga-specific functionality

Since much of the initial work and testing for the PiStorm was done on Amiga computers, a number of extended features are available when the PiStorm is paired with for instance an Amiga 500:
* Kickstart ROM mapping: 1.3, 2.0, 3.1, anything you might own and have dumped in a byteswapped format. Extended ROM mapping as well for instance with the CDTV extended BIOS.
  * An A1200 3.1+ Kickstart ROM is currently recommended, as this one has the most dynamic automatic configuration on boot.
* Fast RAM: Z2, Z3 and CPU local Fast can be mapped for high performance memory available to the CPU only on the PiStorm side of things.
* Virtual SCSI: PiSCSI, a high performance virtual SCSI interface for mapping raw RDB disk images or physical storage devices connected to the Pi for use on the Amiga.
* RTG: PiGFX, a virtual RTG board with almost all P96-supported functionality supported and accelerated.
* Some other things: Most likely I forgot something while writing this, but someone will probably tell me about it.

# Simple quickstart

* Download Raspberry Pi OS from https://www.raspberrypi.org/software/operating-systems/, the Lite version is recommended as the windowing system of the Full version adds a lot of extra system load which may impact performance. **Note: You must use the 32bit version of Pi OS.** 
* Write the Image to a SD Card. 8GB is plenty for the PiStorm binaries and required libraries, but if you wish to use large hard drive images or sometthing with it, go with a bigger card.
* Install the PiStorm adapter in place of the orignal CPU in the system, for instance an Amiga 500.
  Make sure the PiStorm sits flush and correct in the socket.
  When installed in an Amiga 500, The correct orientation on the PiStorm is with the USB port facing toward you and the HDMI port facing to the right.
  If the PiStorm does not stay in place properly (popping out of the CPU socket) then bend the pins of the PiStorm very very very slightly outwards.
  Double check that all is properly in place and no pins are bent.
* Connect an HDMI Display and a USB keyboard to the PiStorm. Using a USB Hub is possible, an externally powered hub is recommended.
  Connect the Amiga to the PSU and PAL Monitor
* Insert the SD into the Raspberry Pi, Power on the Amiga now. You should see a Rainbow colored screen on the HDMI Monitor and the PiStorm booting.

* When the boot process is finished (on the first run it reboots automatically after resizing the filesystems to your SD) you should be greeted with the login prompt.
* Log in as the default user, typically user: `pi` and password: `raspberry`. (The keyboard is set to US Layout on first boot!)
* Run `sudo raspi-config`
* Set up your preferences like keyboard layout, language, etc. It is recommended to set the screen resolution to 1280x720.
* Set up your Wi-Fi credentials
* Enable SSH at boot time
* Exit raspi-config

You can now reach the PiStorm over SSH, check your router web/settings page to find the IP of the PiStorm, or run `ifconfig` locally on the PiStorm from the console.

Now the final steps to get things up and running, all of this is done from a command prompt (terminal) either locally on the PiStorm or over ssh:
* `sudo apt-get update`
* `sudo apt full-upgrade` (If you get mysterious 'not found' messages from running the line in the next step.)
* `sudo apt-get install git libasound2-dev`
* `git clone https://github.com/captain-amygdala/pistorm.git`
* `cd pistorm`
* `make`

**Important note:** If you are using **Raspberry Pi OS "Bullseye"**, the main graphics backend for the OS has changed from dispmanx to DRM, and you need to follow these steps instead of just running `make`:
* First run `sudo apt-get install libdrm-dev libegl1-mesa-dev libgles2-mesa-dev libgbm-dev` to install the DRM OpenGL/ES libraries, which are for some reason not included with the distro by default. These are necessary to link the graphics output library (raylib).
* Then finally, run `make PLATFORM=PI3_BULLSEYE` for the emulator to compile successfully.

**Important note:** If you are using **Raspberry Pi OS "Bookworm"**, the main graphics backend for the OS has changed from dispmanx to DRM, and you need to follow these steps instead of just running `make`:
* First run `sudo apt-get install libdrm-dev libegl1-mesa-dev libgles2-mesa-dev libgbm-dev libraspberrypi-dev` to install the DRM OpenGL/ES libraries, which are for some reason not included with the distro by default. These are necessary to link the graphics output library (raylib), librasberrypi-dev is necessary to avoid the build failing due to `vc_tvservice.h` not being present.
* Then finally, run `make PLATFORM=PI3_BULLSEYE` for the emulator to compile successfully.

Next up, follow the steps for installing the FPGA bitstream update below. (Scroll down.)

If you are running the PiStorm in an Amiga computer, you can start the emulator with a basic default Amiga config by typing `sudo ./emulator --config amiga.cfg`.  
In addition, the emulator will attempt to load a file called `default.cfg` if no config file is specified on the command line, so if you wish for the emulator to start up with for instance the basic default Amiga config, you can copy `amiga.cfg` to `default.cfg`.  
**Important note:** Try not to edit the sample config files such as `amiga.cfg`, always save them under a different name, for instance one directory level below the `pistorm` directory.  
One way to do this would be to copy for instance `amiga.cfg` like this: `cp ./amiga.cfg ../amiga.cfg` and then running the emulator using `sudo ./emulator --config ../amiga.cfg`. This way, you will never have any problems using `git pull` to update your PiStorm repo to the latest commit.

To exit the emulator you can press `Ctrl+C` (on the keyboard or over SSH) or press `Q` on the keyboard connected to the Raspberry Pi.

For Amiga, there is currently no Gayle or IDE controller emulation available, but PiSCSI can now autoboot RDB/RDSK hard drive images (and physical drives), with Kickstart 2.0 and up. Check out the readme in `platforms/amiga/piscsi` for more detailed information.

# Remote keyboard and mouse control (SSH)

The emulator can accept keyboard and mouse events from another machine, for example a Mac, while the physical
inputs keep working (the two sources are merged).

1. Add this line to your `.cfg` file (Amiga platform only). The port is only opened on `127.0.0.1`, so nothing is exposed on the network:

   ```
   remoteinput 7777
   ```

2. On the Mac, install the dependency and run the client. It opens the SSH tunnel for you and grabs the keyboard and mouse:

   ```
   pip3 install pyobjc-framework-Quartz
   ./tools/remote-input/mac_client.py --ssh pi@raspberrypi.local
   ```

   macOS asks for the *Input Monitoring* and *Accessibility* permissions for your terminal app on first use.
   `Control+Option+G` releases or re-grabs the inputs, `Control+Option+Q` quits. The Mac Command keys are the Amiga keys.

The protocol is line based and can be driven by hand through the tunnel (`nc 127.0.0.1 7777`), see `input/remote_input.h`:
`K <linux key code> <1|0>`, `M <dx> <dy>`, `B <button mask>`, `J <joystick mask>`, `P`. The mouse wheel is not forwarded.
A client that disconnects has all its keys, buttons and joystick directions released automatically. The Amiga key queue holds 255 events,
so clients should avoid sending key bursts faster than a few hundred events per second.

### Key mapping

The client sends physical key positions, so the layout of the Mac keyboard does not matter. The letters, digits and
punctuation keys land on the Amiga key at the same position (the extra ISO key next to the left Shift is the Amiga
`<>` key). The other keys:

| Mac key | Amiga key | Remark |
|---|---|---|
| Left / Right Command | Left / Right Amiga | |
| Left / Right Option | Left / Right Alt | |
| Left or Right Control | Ctrl | there is a single Amiga Ctrl |
| Shift, Caps Lock | Shift, Caps Lock | Caps Lock is a latching key on the Amiga too |
| Return, Tab, Space, Escape | Return, Tab, Space, Esc | |
| Delete (backspace) | Backspace | |
| Forward Delete | Del | |
| **Home** (`Fn+←` on a laptop) | **Help** | the only Mac key that gives Help |
| Page Up | Keypad `(` | |
| F1 to F10 | F1 to F10 | F10 is the default WHDload quit key |
| Arrow keys | Cursor keys | |
| Keypad `0`-`9`, `.`, `+`, `-`, `/`, Enter | same Amiga keypad keys | |
| **Keypad `*`** | **Keypad `*`** | Amiga raw key `$5D`, the "PrtScr" quit key of some WHDload slaves (Battle Squadron) |

No Amiga key is sent for **F11, F12, End, Page Down**, the **Help/Insert** key of extended Mac keyboards, F13 and above, nor
the other keys not listed here. The table is `MAC_TO_LINUX` in `tools/remote-input/remote_core.py` (Mac virtual key
code to Linux key code) followed by `keymap_amiga` in `input/input.c` (Linux key code to Amiga raw key).

WHDload quits on the key set by the slave, or by its `QuitKey=` tooltype (Deluxe Galaga: F10, Battle Squadron: keypad
`*`). A Mac keyboard without a numeric keypad cannot type the keypad `*`: for such a slave, set `QuitKey=` to a key from
the table above. Home gives Help for slaves that quit on Help.

### USB gamepad on Amiga port 2

USB gamepads plugged into the Mac (any HID joystick or gamepad, read through IOHIDManager) are presented as a digital
joystick on the Amiga **port 2**, while the keyboard and mouse are grabbed. The hat switch and the left stick move,
button 1 is fire and button 2 is the second button. The mouse stays on port 1. Releasing the capture releases the
gamepad too. `J <mask>` is the protocol line: 1 up, 2 down, 4 left, 8 right, 16 fire, 32 second button, 0 = idle.
While a direction or button is pressed it replaces port 2 (`JOY1DAT`, fire on `CIAAPRA` bit 7, second button on
`POTGOR` bit 14); when idle the real port 2 is read, so a real joystick still works. This only changes the values
PiStorm hands back to the emulated 68000 when it reads these registers, nothing is driven on the Amiga's ports.
`mac_client.py --no-gamepad` turns it off. Generic gamepads report their elements differently, so a model may need
adjusting in `tools/remote-input/gamepad.py`.

### Diagnostics

`make REMOTE_DIAG=1 PLATFORM=...` builds verbose diagnostics for the remote input (CIAADAT and joystick access logs, stuck key queue report with CPU sampling, see `input/remote_diag.h`); a normal `make` leaves them out. Switching the option rebuilds the few objects that depend on it.

## PiStorm Remote, the macOS application

`tools/remote-input/` also contains a small windowed version of the client, launched from the Finder. It shows the
connection status (grey: disconnected, orange: connecting, blue: connected, green: capturing, red: error), keeps the
host, user and ports between launches, and stores the SSH password in the macOS Keychain, never in a file.

Build it once on the Mac (needs Xcode command line tools, which provide `python3`):

```
cd tools/remote-input
./build_app.sh --install        # builds "PiStorm Remote.app" and copies it to /Applications
```

Then open *PiStorm Remote* from the Finder or Launchpad, fill in the Raspberry Pi address, the SSH user and the
password, and press *Connecter*. On first launch macOS asks for the *Accessibility* and *Input Monitoring*
permissions for the application. Leave the password empty to use an SSH key or the ssh-agent instead.
The new host keys are trusted on first use, a changed key is refused. Settings live in
`~/Library/Application Support/PiStormRemote/settings.json`. Rebuilding the application changes its signature, so
macOS asks for the permissions again after a rebuild.

# CPLD bitstream update :

Install OpenOCD:
`sudo apt-get install openocd`

Run the CPLD update with `./flash.sh`, this will automatically detect your CPLD version and flash appropriately.

If successful "Flashing successful!" will appear, if not it will fail with "Flashing failed" and `nprog_log.txt` will be created with more details.

## A2088 Bridgeboard and other Zorro II cards: the `oldx` firmware (EPM240)

With the experimental firmware, or with the LemaruX `longer_hold` firmware, an A2088 Bridgeboard failed on one setup in
one of two ways: PC-Mono reports a random `E0000h Optional ROM bad checksum` (sporadic single-byte write errors into
the card's shared RAM), or the board is not autoconfigured at all (it is missing from SysInfo and `janus.library` cannot
be opened). `rtl/pistorm_oldx.v` is a firmware for the **EPM240** that works around this. It is based on the old state
machine (the one before commit `d602910`, "Improve 68k cycle state machine") and, for **writes** with A23..A21 != 0
(addresses `$200000` and up, i.e. outside Chip RAM), it keeps the address and write data valid for 140 ns after the start
of S7 and holds the Pi back meanwhile. Chip RAM accesses and reads keep the original timing.

Flash it with:

```
./nprog_240_oldx.sh
```

then **cold boot the Amiga** (power cycle, not just a reset). The emulator must not be running while flashing.

Tested on an Amiga 2000 with a Raspberry Pi Zero 2W, an EPM240 and an A2088 (manufacturer 513, product 1, 512 KB at
`$200000`, `janus.library` 36.83, PC-Mono 2.411): the board is detected at every cold boot, PC-Mono is stable, and the
SysInfo "Chip Speed" is 0.92 relative to an A600.

Results of the firmwares compared on that setup:

| Firmware | A2088 detected | PC-Mono | SysInfo Chip Speed vs A600 |
|---|---|---|---|
| experimental (`d602910` and later, and variants with longer hold, 4-clock /AS gap, late read latch) | no | - | 1.00 |
| LemaruX `longer_hold` (binary only) | yes | random checksum errors | not measured |
| LemaruX `long_data` ([PiStorm-Firmware](https://github.com/LemaruX/PiStorm-Firmware), binary only) | yes | stable | 0.73 |
| `oldx` (this repository) | yes | stable | 0.92 |

Why the experimental state machine does not autoconfigure the A2088 on this setup is not known. If you only need the
fastest Chip RAM accesses and have no Zorro II card that misbehaves, keep using the experimental firmware.

An unrelated bug was fixed along the way: odd-address 16/32-bit writes were sent byte-swapped by `emulator.c`.
`platforms/amiga/pistorm-dev/pistorm_dev_amiga/a2088test.c` builds the Amiga tool `A2088Test` used to find it
(`LIST` lists the boards, `ODD` tests odd-address accesses, `DUMP <mfg> <prod> [file]` is a read-only dump of a board
with a check of the option ROM checksum). Do not write to a live bridgeboard's RAM with it: the 8088 uses that memory.

### Rebuilding the firmware

The bitstreams are built with Quartus Prime **20.1.1 Lite** (not Pro) for the EPM240T100C5 (MAX II, `EPM570T100C5` for
the larger part). Copy the Verilog source as `pistorm.v` next to `pistorm.qsf`, select the device in the `.qsf`, then:

```
quartus_sh --flow compile pistorm
quartus_cpf -c -q 100KHz -g 3.3 -n p output_files/pistorm.pof out.svf
```

The design sits at the 200 MHz limit (internal worst slack close to 0 ns): try the fitter seeds 1 to 8 and keep the
best one (`oldx` uses seed 7), and avoid adding logic in the state machine path. With this toolchain the `.svf` files
of the current `rtl/` reproduce bit for bit (except for the date comment, and the CRLF line endings of the older
files); the `.svf` files of older commits do not.

# HDD activity LED patch

A small patch for the PI ZERO 2W that, when used with this schematic, allows you to control the hard drive's activity LED using the Raspberry Pi's ACT LED.
![Schematic](https://user-images.githubusercontent.com/68509630/170677291-d2b9ee67-50e2-4a0e-9966-0dc7c0f72339.png)

**Please note: This patch has only been tested on the Pi Zero 2W and Amiga 2000.**

## Raspberry Pi OS Bookworm

On Bookworm the default trigger of the ACT LED is `actpwr`, so the LED does not blink on SD card accesses during emulation. Switch it back to `mmc0` by adding this line to the `[all]` section (at the end) of `/boot/firmware/config.txt` (formerly `/boot/config.txt`), then reboot:

```
dtparam=act_led_trigger=mmc0
```

Check with `cat /sys/class/leds/ACT/trigger`: the active trigger is shown between brackets (`[mmc0]`). For a quick test without rebooting: `echo mmc0 | sudo tee /sys/class/leds/ACT/trigger`.