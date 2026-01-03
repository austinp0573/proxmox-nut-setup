# Proxmox NUT Setup

Largely adapted from [this](https://www.kreaweb.be/diy-home-server-2021-software-proxmox-ups/) tutorial.

## 1. Connect the UPS to the Host you intend to be the NUT server.
- In my case this is an Eaton 5P1500 that uses a USB-B to USB-A connector.

## 2. Run `lsusb` to list USB devices.
- Output should be something like the following:
```bash
root@pf-box:~# lsusb
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 003: ID 0463:ffff MGE UPS Systems UPS
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
```
- As you can see, there's a UPS device listed on `Bus 001 Device 003: ID 0463:ffff MGE UPS Systems UPS`.



## 3. Install NUT.

```bash
apt install nut nut-monitor -y
```

## 4. Use `nut-scanner` utility to detect/list NUT compatable devices.
- Output should look something like the following:

```bash
nut-scanner -U
# Sample output below:
Scanning USB bus.
[nutdev1]
        driver = "usbhid-ups"
        port = "auto"
        vendorid = "0463"
        productid = "FFFF"
        product = "Eaton 5P"
        serial = "xxxxxxxxxx"
        vendor = "EATON"
        bus = "001"
        device = "003"
        busport = "009"
        ###NOTMATCHED-YET###bcdDevice = "0202"
```

## 5. Configure `/etc/nut/nut.conf`

[nut.conf documentation](https://networkupstools.org/docs/man/nut.conf.html)

- backup `/etc/nut/nut.conf`:

```bash
      cp /etc/nut/nut.conf /etc/nut/nut.example.conf
```

- Edit /etc/nut/nut.conf:

```bash
      vim /etc/nut/nut.conf
```

- Clear the contents of the file `:%d`
- Then add `MODE=netserver`
- File should look like:

```bash
MODE=netserver
```

## 6. Configure `/etc/nut/ups.conf`

[ups.conf documentation](https://networkupstools.org/docs/man/ups.conf.html)

- Backup `/etc/nut/ups.conf`.

```bash
cp /etc/nut/ups.conf /etc/nut/ups.example.conf
```

- Clear the contents of `/etc/nut/ups.conf`.
- Add the following to `/etc/nut/ups.conf`:
- (Add values corresponding to your output of `nut-scanner -U` in the bottom section describing the UPS)

```bash
pollinterval = 15
maxretry = 3

offdelay = 120
ondelay = 240

[<whatever name you want to give the ups>]
    driver = usbhid-ups
    port = auto
    desc = "an optional description"
    vendorid = 0463
    productid = FFFF
    serial = xxxxxxxxxx
```

- After saving the file it can be tested using:

```bash
upsdrvctl start
# output should look something like the following:
Network UPS Tools - UPS driver controller 2.8.1
Network UPS Tools - Generic HID driver 0.52 (2.8.1)
USB communication driver (libusb 1.0) 0.46
Duplicate driver instance detected (PID file /run/nut/usbhid-ups-eaton.pid exists)! Terminating other driver!
Using subdriver: MGE HID 1.46
```

## 7. Configure `/etc/nut/upsd.conf`.

[upsd.conf documentation](https://networkupstools.org/docs/man/upsd.conf.html)

- Backup `/etc/nut/upsd.conf`.

```bash
cp /etc/nut/upsd.conf /etc/nut/upsd.example.conf
```

- Edit `/etc/nut/upsd.conf`.

```bash
vim /etc/nut/upsd.conf

# Add the following Lines to /etc/nut/upsd.conf

LISTEN 0.0.0.0 3493
LISTEN :: 3493
```

## 8. Configure `/etc/nut/upsd.users`.

[upsd.users documentation](https://networkupstools.org/docs/man/upsd.users.html)

- Backup `/etc/nut/upsd.users`.

```bash
cp /etc/nut/upsd.users /etc/nut/upsd.example.users
```

- Edit `/etc/nut/upsd.users`.

```bash
vim /etc/nut/upsd.users

# clear the file with ':%d'
# Add the following to the upsd.users, substituting where appropriate
# Contents of this file should be pure ASCII (character codes not in range would be ignored with a warning message).
# Password must not contain anything that would interefere with parsing

[upsadmin]
# Administrative user
password = ********
# Allow changing values of certain variables in the UPS.
actions = SET
# Allow setting the "Forced Shutdown" flag in the UPS.
actions = FSD
# Allow all instant commands
instcmds = ALL
upsmon master

[upsuser]
# Normal user
password = ********
upsmon slave
```

## 9. Configure `/etc/nut/upsmon.conf`.

[upsmon.conf documentation](https://networkupstools.org/docs/man/upsmon.conf.html)

- Backup `/etc/nut/upsmon.conf`

```bash
vim /etc/nut/upsmon.conf

# Delete all with ':%d'
# Add the following lines, substituting where appropriate.
# Contents of this file should be pure ASCII (character codes not in range would be ignored with a warning message).
# Password must not contain anything that would interefere with parsing

RUN_AS_USER root
MONITOR apc@localhost 1 upsadmin ******* master

MINSUPPLIES 1
SHUTDOWNCMD "/sbin/shutdown -h"
NOTIFYCMD /usr/sbin/upssched
POLLFREQ 4
POLLFREQALERT 2
HOSTSYNC 15
DEADTIME 24
MAXAGE 24
POWERDOWNFLAG /etc/killpower

NOTIFYMSG ONLINE "UPS %s on line power"
NOTIFYMSG ONBATT "UPS %s on battery"
NOTIFYMSG LOWBATT "UPS %s battary is low"
NOTIFYMSG FSD "UPS %s: forced shutdown in progress"
NOTIFYMSG COMMOK "Communications with UPS %s established"
NOTIFYMSG COMMBAD "Communications with UPS %s lost"
NOTIFYMSG SHUTDOWN "Auto logout and shutdown proceeding"
NOTIFYMSG REPLBATT "UPS %s battery needs to be replaced"
NOTIFYMSG NOCOMM "UPS %s is unavailable"
NOTIFYMSG NOPARENT "upsmon parent process died - shutdown impossible"

NOTIFYFLAG ONLINE   SYSLOG+WALL+EXEC
NOTIFYFLAG ONBATT   SYSLOG+WALL+EXEC
NOTIFYFLAG LOWBATT  SYSLOG+WALL+EXEC
NOTIFYFLAG FSD      SYSLOG+WALL+EXEC
NOTIFYFLAG COMMOK   SYSLOG+WALL+EXEC
NOTIFYFLAG COMMBAD  SYSLOG+WALL+EXEC
NOTIFYFLAG SHUTDOWN SYSLOG+WALL+EXEC
NOTIFYFLAG REPLBATT SYSLOG+WALL
NOTIFYFLAG NOCOMM   SYSLOG+WALL+EXEC
NOTIFYFLAG NOPARENT SYSLOG+WALL

RBWARNTIME 43200
NOCOMMWARNTIME 600

FINALDELAY 5
Replace ******** with your own password(s).

# Tip :
# If you frequently loose the USB connection (data becomes stale) between your server and the UPS, then change the values for :
# POLLFREQ
# POLLFREQALERT (= POLLFREQ / 2)
# DEADTIME (= POLLFREQ * 6)
# MAXAGE (= POLLFREQ * 6)
```

## 10. Configure `/etc/nut/upssched.conf`.

[upssched.conf documentation](https://networkupstools.org/docs/man/upssched.conf.html)

- Backup `/etc/nut/upssched.conf`.

```bash
cp /etc/nut/upssched.conf /etc/nut/upssched.example.conf
```

- Edit `/etc/nut/upssched.conf`.

```bash
vim /etc/nut/upssched.conf

# Delete all with ':%d'
# Add the following lines, substituting where neccessary.

CMDSCRIPT /etc/nut/upssched-cmd
PIPEFN /etc/nut/upssched.pipe
LOCKFN /etc/nut/upssched.lock

AT ONBATT * START-TIMER onbatt 30
AT ONLINE * CANCEL-TIMER onbatt online
AT LOWBATT * EXECUTE onbatt
AT COMMBAD * START-TIMER commbad 30
AT COMMOK * CANCEL-TIMER commbad commok
AT NOCOMM * EXECUTE commbad
AT SHUTDOWN * EXECUTE powerdown
AT SHUTDOWN * EXECUTE powerdown

# A tip from TechnoTim : 
# Be sure PIPEFN and LOCKFN point to a folder that esists, I’ve seen it point to /etc/nut/upssched/ instead of /etc/nut/.
# If it does, create the folder or update these variables. mkdir /etc/nut/upssched/
```

## 11. Configure `/etc/nut/upssched-cmd`.

- (If it already exists) Backup `/etc/nut/upssched-cmd`
    - Probably won't already exist
```bash
cp /etc/nut/upssched-cmd
```

- Create/Edit `/etc/nut/upssched-cmd`

```bash
vim /etc/nut/upssched-cmd`

# Delete all with ':%d'
# Add the following, substituting where neccessary:

#!/bin/sh
 case $1 in
       onbatt)
          logger -t upssched-cmd "UPS running on battery"
          ;;
       shutdowncritical)
          logger -t upssched-cmd "UPS on battery critical, forced shutdown"
          /usr/sbin/upsmon -c fsd
          ;;
       upsgone)
          logger -t upssched-cmd "UPS has been gone too long, can't reach"
          ;;
       *)
          logger -t upssched-cmd "Unrecognized command: $1"
          ;;
 esac
```

- Change the permissions of `/etc/nut/upssched-cmd`.

```bash
chmod +x /etc/nut/upssched-cmd
```

12. Restart the services and test to see if they're working.

- Run the following commands to restart the services.

```bash
service nut-server restart
service nut-client restart
systemctl restart nut-monitor
upsdrvctl stop
upsdrvctl start
```

- Test the configuration by running the following:

```bash
upsc <what you named your UPS in section 6>@localhost

# Return should look something like the following:
root@pf-box:/etc/nut# upsc eaton@localhost
Init SSL without certificate database
battery.capacity: 9.00
battery.charge: 100
battery.charge.low: 20
battery.charge.restart: 0
battery.charger.status: resting
battery.energysave: no
battery.energysave.delay: 300
battery.energysave.load: 5
battery.protection: yes
battery.runtime: 7539
battery.type: PbAc
device.mfr: EATON
device.model: Eaton 5P 1500
device.serial: xxxxxxxxxxx
device.type: ups
driver.debug: 0
driver.flag.allow_killpower: 0
driver.name: usbhid-ups
driver.parameter.pollfreq: 30
driver.parameter.pollinterval: 15
driver.parameter.port: auto
driver.parameter.productid: FFFF
driver.parameter.serial: xxxxxxxxxx
driver.parameter.synchronous: auto
driver.parameter.vendorid: 0463
driver.state: quiet
driver.version: 2.8.1
driver.version.data: MGE HID 1.46
driver.version.internal: 0.52
driver.version.usb: libusb-1.0.28 (API: 0x100010a)
input.current: 0.60
input.frequency: 59.9
input.frequency.extended: no
input.frequency.nominal: 60
input.sensitivity: normal
input.transfer.boost.low: 102
input.transfer.high: 151
input.transfer.low: 89
input.transfer.trim.high: 132
input.voltage: 120.2
input.voltage.extended: no
input.voltage.nominal: 120
outlet.1.autoswitch.charge.low: 0
outlet.1.delay.shutdown: 65535
outlet.1.delay.start: 3
outlet.1.desc: PowerShare Outlet 1
outlet.1.id: 1
outlet.1.status: on
outlet.1.switchable: yes
outlet.2.autoswitch.charge.low: 0
outlet.2.delay.shutdown: 65535
outlet.2.delay.start: 6
outlet.2.desc: PowerShare Outlet 2
outlet.2.id: 2
outlet.2.status: on
outlet.2.switchable: yes
outlet.desc: Main Outlet
outlet.id: 0
outlet.switchable: no
output.current: 0.50
output.frequency: 59.9
output.frequency.nominal: 60
output.powerfactor: 0.73
output.voltage: 120.2
output.voltage.nominal: 120
ups.beeper.status: enabled
ups.delay.shutdown: 20
ups.delay.start: 30
ups.efficiency: 51
ups.firmware: 04.02.0001
ups.load: 4
ups.load.high: 105
ups.mfr: EATON
ups.model: Eaton 5P 1500
ups.power: 60
ups.power.nominal: 1440
ups.productid: ffff
ups.realpower: 44
ups.realpower.nominal: 1100
ups.serial: xxxxxxxxxx
ups.shutdown: enabled
ups.start.auto: yes
ups.start.battery: yes
ups.start.reboot: yes
ups.status: OL
ups.test.interval: 2592000
ups.test.result: Done and passed
ups.timer.shutdown: -1
ups.timer.start: -1
ups.type: offline / line interactive
ups.vendorid: 0463
```

## 12. Issues Encountered

- When running `sudo systemctl status nut-client` and `sudo systemctl status nut-monitor` the they were failed.
- I had place a `#` in the password.
- So it's "pure ASCII" with a few exceptions, including `#`.
- Luckily, when I was troubleshooting this, I decided to try using the Network-MS card on the UPS instead of USB.

## 13. Using SNMP instead of USB

- Only minor changes are required to move from the current configuration using USB to SNMP

1. Install nut-snmp

```bash
sudo apt install nut-snmp
```

2. Alter ups.conf

```bash
[<whatever you named your ups>]
    driver = snmp-ups
    port = <the network port IP>
    community = public
    snmp_version = v1
    mibs = auto
    desc = "optional description"
```

3. Commands to test if it's working

```bash
systemctl restart nut-server
upsc <whatever you named your UPS>@localhost
```

4. Assuming no issues with upsd.users password, it would now be using SNMP for communication with the UPS

## 14. Network-MS Management > USB management

- Using a Netword card, allows one to use the card's Web GUI as well as providing a means of SSH access.

- Unfortunately, I bought my UPS used. I was able to get it for a very minimal price because it was not working, but, as I supsected all it required was replacing the capacitors. But because it was not originally mine, the I was locked out of admin access. Newer cards have a way to physically flip a switch to reset the card to default credentials, however the Network-MS card does not. The only way to reset it and achieve admin access is using an Ethernet -> Serial cable. Eaton will sell you this, but I did not want to wait for said cable to arrive.

## 15. Getting Admin access to the Eaton Network-MS card

-This [post](https://www.reddit.com/r/homelab/comments/1ftvl8k/eaton_networkms_card_reset/) on reddit described how someone was able to make their own serial cable and regain access. I, however, do not possess an Adafuit USB to Multi-Protocol Serial Cable.

- Instead, I cut off one end of an ethernet cable, and soldered the appropriate connections to the DB9 side of a DB9 to USB cable.


### Ethernet Wires to DB9 Male Connection Chart

| **Ethernet Wire** | **DB9 Pin** |
| ------ | ------ |
| White-Green | RXD |
| Solid-Green | TXD |
| Solid-Blue | GND | 

### Picture of the Connections

![Picture of the Connections](./connections.jpg)

**1. Find the Device ID**

Plug the USB adapter into your laptop using debian 13 and run:

```bash
dmesg | grep tty
```

Look for a line near the bottom that says something like:

* `usb 1-1: FTDI USB Serial Device converter now attached to ttyUSB0`

**Result** will look something like `/dev/ttyUSB0`.

**2. Connect to the Console**

Use the `screen` utility, which is the standard tool for serial console work.

**Install it (if missing):**

```bash
apt update && apt install screen
```

**Connect:**

```bash
sudo screen /dev/ttyUSB0 9600
```

*(The defaults for Eaton are 9600 baud, 8 data bits, no parity, 1 stop bit. `screen` uses 8N1 by default, so you just need to specify the speed).*

**3. The Interaction**

Once the screen goes blank (or black):

- Press **Enter** two or three times.
- After doing so the terminal will look like the following picture:

![Serial Terminal Options](./network-card-options.jpg)

- `3` -> `Enter`
- Wait for the confirmation message that looks like:

![Reset Admin Credentials](./success.jpg)

- Restart the network card.
- And that's it
- Login: admin
- Password: admin
- Will now work at the Web UI (at the network card IP)

**4. How to Escape (Important)**

Since `screen` takes over your terminal, `Ctrl+C` will not exit.

* **To Quit:** Press **`Ctrl+A`**, then release, then press **`k`**, then **`y`**.

**Troubleshooting Permissions**

If you get a "Permission Denied" error when trying to run screen, it's because your user isn't in the `dialout` group.

* **Fix:** Use `sudo` before the command, or run `chmod 666 /dev/ttyUSB0` to open the port to everyone temporarily.

## Notes

- The included `.conf` files reflect this, but I had an issue where everytime I would do anything that interfered with the UPS communicating with the nut-server, it would immediately panic and shut down.
- This was because in upsmon.conf I had configured `MINSUPPLIES 1`
- Changed this to `0` and the `DEADTIME` to `60` so if I'm resetting the card or anything the proxmox host doesn't panic and shutdown

- Initially I also configured the 2 resident VMs (pfsense and TrueNAS) as nut-clients, but nothing is really gained from that, so I just made sure that `gemu-guest-agent` was enabled and properly functioning in both VMs, and then ensured that the shutdown timeout (Select **VM** -> **Options** -> **Start/Shutdown order**) was set appropriately, so that the VMs would have plenty of time to gracefully shut down before the power was turned off on the host.

- This single source of control seemed easier to maintian with no discernable downside.

---

&nbsp;

**466f724a616e6574**