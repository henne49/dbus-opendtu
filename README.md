# dbus-opendtu

> **Attention:**
> ⚠️Please Update your Installation to latest stable version log file handling⚠️

## Table of contents

- [dbus-opendtu](#dbus-opendtu)
  - [Table of contents](#table-of-contents)
  - [Introduction](#introduction)
  - [Installation](#installation)
    - [Get the code](#get-the-code)
    - [Update the code](#update-the-code)
    - [Configuration](#configuration)
      - [Default options](#default-options)
      - [Inverter options](#inverter-options)
      - [Template options](#template-options)
      - [Error Handling Modes](#error-handling-modes)
    - [Service names](#service-names)
    - [Videos how to install](#videos-how-to-install)
    - [Use Cases](#use-cases)
      - [**Use case 1: Use a PV inverter**](#use-case-1-use-a-pv-inverter)
      - [**Use case 2: Use a battery inverter**](#use-case-2-use-a-battery-inverter)
  - [Usage](#usage)
    - [Check if the script is running](#check-if-the-script-is-running)
    - [How to debug](#how-to-debug)
    - [How to install](#how-to-install)
    - [How to restart](#how-to-restart)
    - [How to uninstall](#how-to-uninstall)
  - [How does it work](#how-does-it-work)
    - [Pictures](#pictures)
  - [ESS Feed-in Control (zero feed-in)](#ess-feed-in-control-zero-feed-in)
  - [Tested Devices](#tested-devices)
  - [Frequently asked Questions](#frequently-asked-questions)
  - [Troubleshooting](#troubleshooting)
    - [Security settings in OpenDTU](#security-settings-in-opendtu)
  - [Inspiration](#inspiration)
  - [Further reading](#further-reading)
    - [used Documentation](#used-documentation)
    - [Discussions on the web](#discussions-on-the-web)

---

## Introduction

This project integrates (supported) Hoymiles Inverter into Victron Energy's (Venus OS) ecosystem.
It works upon [openDTU](https://github.com/tbnobody/OpenDTU) respectively [AhoyDTU](https://github.com/lumapu/ahoy) and also with other generic REST Devices (template configuration needed to include them).

![title-image](img/open-dtu.png)

---

## Installation

With the scripts in this repo, it should be easy possible to install, uninstall, restart a service that connects the OpenDTU or Ahoy to the VenusOS and GX devices from Victron.

### Get the code

Download the archive of the latest release and copy its contents to `/data/dbus-opendtu`. Afterwards call the `install.sh` script.

The following commands should do everything for you:

```bash
VER=$(curl -s https://api.github.com/repos/henne49/dbus-opendtu/releases/latest | sed -n 's/.*"tag_name": *"\([^"]*\)".*/\1/p')
wget -O main.zip "https://github.com/henne49/dbus-opendtu/archive/refs/tags/${VER}.zip"
rm -rf /data/dbus-opendtu-new && mkdir -p /data/dbus-opendtu-new
unzip -q main.zip -d /data/dbus-opendtu-new
mkdir -p /data/dbus-opendtu
cp -R /data/dbus-opendtu-new/*/. /data/dbus-opendtu/
chmod a+x /data/dbus-opendtu/*.sh
```

⚠️**Edit the following configuration file according to your needs before proceeding**⚠️ see [Configuration](#configuration) for details.

```bash
cp /data/dbus-opendtu/config.example /data/dbus-opendtu/config.ini
nano /data/dbus-opendtu/config.ini
```

The last step is to install the service and remove the downloaded files:

```bash
/data/dbus-opendtu/install.sh
/data/dbus-opendtu/restart.sh
cat /data/dbus-opendtu/version.txt
rm -f main.zip && rm -rf /data/dbus-opendtu-new
```

Check configuration after that - because the service is already installed and running. In case of wrong connection data (host, username, pwd) you will spam the log-file! Also, check to **set a** proper (minimal) **log level**

### Update the code

Download the archive of the latest release, unpack it and copy its **contents** over `/data/dbus-opendtu`. `config.ini` is not part of the archive, so your configuration survives; a copy is still kept as `config.backup`. Afterwards `install.sh` re-registers the service and `restart.sh` starts the new code.

```bash
cd /data
cp /data/dbus-opendtu/config.ini /data/dbus-opendtu/config.backup
VER=$(curl -s https://api.github.com/repos/henne49/dbus-opendtu/releases/latest | sed -n 's/.*"tag_name": *"\([^"]*\)".*/\1/p')
wget -O main.zip "https://github.com/henne49/dbus-opendtu/archive/refs/tags/${VER}.zip"
rm -rf /data/dbus-opendtu-new && mkdir -p /data/dbus-opendtu-new
unzip -q main.zip -d /data/dbus-opendtu-new
cp -R /data/dbus-opendtu-new/*/. /data/dbus-opendtu/
chmod a+x /data/dbus-opendtu/*.sh
/data/dbus-opendtu/install.sh
/data/dbus-opendtu/restart.sh
cat /data/dbus-opendtu/version.txt
rm -f main.zip && rm -rf /data/dbus-opendtu-new
```

> [!IMPORTANT]
> The `/.` at the end of the `cp` line is not optional. The archive unpacks into a directory named after the tag (`dbus-opendtu-2.3.0/`), so `cp -R source/* /data/dbus-opendtu/` would copy that directory *into* the target instead of its contents. `version.txt` would keep the old number and the service would keep running the old code — the update looks successful while nothing changed.

Always read the version printed by `cat /data/dbus-opendtu/version.txt` before deleting the downloaded files: it has to show the release you just fetched. If it shows the previous number, the copy landed in a subdirectory of `/data/dbus-opendtu` and has to be repeated with the trailing `/.`.

If the script does not work or start, please check the config.example file and update your config.ini. Or reconfigure the config.example with your configuration and save as config.ini. The process also creates a copy of your old config.ini called config.backup.

### Configuration

Within the project there is a file `/data/dbus-opendtu/config.ini`. Most important is the DTU variant, Host and Username and Password, if you use authentication.

#### Default options

| Config value             | Explanation                                                                                                                                                                           |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| SignOfLifeLog            | Time in minutes how often a status is added to the log-file `current` with log-level INFO                                                                                             |
| NumberOfTemplates        | Number ob Template Inverter to query                                                                                                                                                  |
| DTU                      | Which DTU to be used ahoy, opendtu or template REST devices Valid options: opendtu, ahoy, template. template is template only, ahoy and opendtu can use a dtu and templates together. |
| NumberOfInvertersToQuery | Number of Inverters to query. Set a value larger than "0" when not all inverters should be considered. \*1                                                                            |
| useYieldDay              | send YieldDay instead of YieldTotal. Set this to 1 to prevent VRM from adding the total value to the history on one day. E.g. if you don't start using the inverter at 0.             |
| ESP8266PollingIntervall  | For ESP8266 reduce polling intervall to reduce load, default 10000ms                                                                                                                  |
| OpenDTUPollingIntervall  | How often an OpenDTU is polled, in ms. Raise this if the DTU gets slow with many inverters. Default: 5000ms                                                                            |
| MaxFetchTries            | How often a failed HTTP call is attempted before the value is dropped. Every attempt blocks the mainloop for up to HTTPTimeout, so lowering this keeps the dbus service responsive while the DTU is slow. Default: 3 |
| Logging                  | Valid options for log level: CRITICAL, ERROR, WARNING, INFO, DEBUG, NOTSET, to keep logfile small use ERROR or CRITICAL                                                               |
| MaxAgeTsLastSuccess      | Maximum accepted age of ts_last_success in Ahoy status message. If ts_last_success is older than this number of seconds, values are not used. Set this to < 0 to disable this check.  |
| DryRun                   | Set this to a value different to "0" to prevent values from being sent. Use this for debugging or experiments.                                                                        |
| Host                     | IP or hostname of ahoy or OpenDTU API/web-interface                                                                                                                                   |
| HTTPTimeout              | Timeout when doing the HTTP request to the DTU or template. Default: 2.5 sec                                                                                                          |
| Username                 | use if authentication required, leave empty if no authentication needed                                                                                                               |
| Password                 | use if authentication required, leave empty if no authentication needed                                                                                                               |
| MinRetriesUntilFail      | Minimum number of consecutive update failures before entering error state (StatusCode=10, zero values). Default is 3.                                                                 |
| RetryAfterSeconds        | If AhoyDTU/OpenDTU is not reachable, try to reconnect after this many seconds. Default is 120.                                                                                        |
| ErrorMode                | Error handling mode: `retrycount` (default, error after N failures) or `timeout` (error after a time period without success). See section below for details.                          |

\*1: Please assure that the order is correct in the DTU, we can only extract the first one in a row.

#### Inverter options

This applies to each `INVERTER[X]` section. X is the number of Inverter starting with 0. So the first inverter is INVERTER0, the second INVERTER1 and so on.

> [!IMPORTANT]
> `X` is the position of the inverter in the DTU's API response (the `inverters` array of `/api/livedata/status`) — **not** the order shown in the OpenDTU web UI. The UI sorts by each inverter's `order` field, and that field may differ from the position in the API response, which is what this project uses.
>
> Before assigning `DeviceInstance` or `Phase`, compare `id` and `order` in `/api/inverter/list`. Afterwards verify that each D-Bus service reports the serial you expect:
>
> ```bash
> dbus-send --system --print-reply --dest=com.victronenergy.pvinverter.http_{DeviceInstance} \
>     /Serial com.victronenergy.BusItem.GetValue
> ```
>
> Getting this wrong fails silently: all inverters show up, but `Phase` and `DeviceInstance` are attached to the wrong device.

| Config value   | Explanation                                                                    |
| -------------- | ------------------------------------------------------------------------------ |
| Phase          | which Phase L1, L2, L3 to show; use 3P for three-phase-inverters \*1           |
| DeviceInstance | Unique ID identifying the OpenDTU in Venus OS                                  |
| AcPosition     | Position shown in Remote Console (0=AC input 1; 1=AC output; 2=AC input 2) \*2 |
| Servicename    | e.g. com.victronenergy.pvinverter see [Service names](#service-names)          |

\*1: Use 3P to split power equally over three phases (use this for Hoymiles three-phase micro-inverters as they report total power only, not seperated by phase).

\*2 Important for proper visualization in Venus OS / VRM. NOTE: in GUI-v2 it is possible to change the position of the inverter within the GUI, but this change is not saved and does not survive a service restart. To permanently fix it, please edit config.ini properly.

#### Template options

This applies to each `TEMPLATE[X]` section. X is the number of Template starting with 0. So the first template is TEMPLATE0, the second TEMPLATE1 and so on.

| Config value           | Explanation                                                                                                          |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Host                   | IP or hostname of Template API/web-interface                                                                         |
| Username               | use if authentication required, leave empty if no authentication needed                                              |
| Password               | use if authentication required, leave empty if no authentication needed                                              |
| DigestAuth             | TRUE if authentication is required using Digest Auth, as for Shelly Plus Devices, False if you Basic Auth to be used |
| CUST_SN                | Serialnumber to register device in VenusOS                                                                           |
| CUST_API_PATH          | Location of REST API Path for JSON to be used                                                                        |
| CUST_POLLING           | Polling interval in ms for Device                                                                                    |
| CUST_Total             | Path in JSON \*4 where to find total Energy                                                                          |
| CUST_Total_Mult        | Multiplier to convert W per minute for example in kWh                                                                |
| CUST_Total_Default     | [optional] Default value if no value is found in JSON                                                                |
| CUST_Power             | Path in JSON \*4 where to find actual Power                                                                          |
| CUST_Power_Mult        | Multiplier to convert W in negative or positive                                                                      |
| CUST_Power_Default     | [optional] Default value if no value is found in JSON                                                                |
| CUST_Voltage           | Path in JSON \*4 where to find actual Voltage                                                                        |
| CUST_Voltage_Default   | [optional] Default value if no value is found in JSON                                                                |
| CUST_Current           | Path in JSON \*4 where to find actual Current                                                                        |
| CUST_Current_Default   | [optional] Default value if no value is found in JSON                                                                |
| CUST_DCVoltage         | Path in JSON *4 where to find actual DC Voltage (e.g. Batterie voltage) *2                                           |
| CUST_DCVoltage_Default | [optional] Default value if no value is found in JSON                                                                |
| Phase                  | which Phase L1, L2, L3 to show; use 3P for three-phase-inverters \*3                                                 |
| DeviceInstance         | Unique ID identifying the OpenDTU in Venus OS                                                                        |
| AcPosition             | Position shown in Remote Console (0=AC input 1; 1=AC output; 2=AC input 2 please do not use)                         |
| Name                   | Name to be shown in VenusOS, use a descriptive name                                                                  |
| Servicename            | e.g. com.victronenergy.pvinverter see [Service names](#service-names)                                                |

\*2: is only used if Servicename is com.victronenergy.inverter

\*3: Use 3P to split power equally over three phases (use this for Hoymiles three-phase micro-inverters as they report total power only, not seperated by phase).

\*4: Path in JSON: use keywords and array index numbers separated by `/`. Example (compare [tasmota_shelly_2pm.json](docs/tasmota_shelly_2pm.json)): `StatusSNS/ENERGY/Current/0` fetches dictionary (map) entry `StatusSNS` containting an entry `ENERGY` containing an entry `Current` containing an array where the first element (index 0) is taken.

---

#### Error Handling Modes

The error handling behavior of dbus-opendtu can be configured using the `ErrorMode` and `ErrorStateAfterSeconds` options in your configuration file. This allows you to choose between two flexible strategies for handling communication errors with your DTU (Data Transfer Unit):

##### 1. `retrycount` Mode (Default)

- **Behavior:**
  - The system will attempt to update data from the DTU on every cycle.
  - If a number of consecutive update attempts fail (as set by `MinRetriesUntilFail`), the system enters an error state:
    - All DBus values are set to zero.
    - The DBus `StatusCode` is set to 10 (error).
  - After waiting for `RetryAfterSeconds`, the system will attempt to reconnect and recover.
- **Configuration:**
  - `ErrorMode=retrycount`
  - `MinRetriesUntilFail=3` (default)
  - `RetryAfterSeconds=120` (default)

##### 2. `timeout` Mode

- **Behavior:**
  - The system always attempts to reconnect and refresh data every `RetryAfterSeconds`.
  - Zero values and error state are only set if the time since the last successful update exceeds `ErrorStateAfterSeconds`.
  - This means the system will keep trying to reconnect, but will only show an error after a defined timeout period has passed without success.
- **Configuration:**
  - `ErrorMode=timeout`
  - `ErrorStateAfterSeconds=600` (for example, 10 minutes)
  - `RetryAfterSeconds=120` (default)

##### Example Configuration

```
# Error handling mode: "retrycount" (default, as before) or "timeout" (after a time period)
ErrorMode=timeout
# For "timeout" mode:
ErrorStateAfterSeconds=600
# For both modes:
RetryAfterSeconds=120
MinRetriesUntilFail=3
```

##### Summary Table

| Mode       | When are zero values set?              | When is reconnect attempted?      |
| ---------- | -------------------------------------- | --------------------------------- |
| retrycount | After N consecutive failures           | After `RetryAfterSeconds`         |
| timeout    | After `ErrorStateAfterSeconds` timeout | Always, every `RetryAfterSeconds` |

Choose the mode that best fits your reliability and error reporting needs. For most users, the default `retrycount` mode is sufficient. Use `timeout` mode if you want to avoid error states for short outages and only show errors after a longer period without successful updates.

### Service names

The following servicenames are supported:

- com.victronenergy.pvinverter
- com.victronenergy.inverter (non-PV - see below)
- others might work but are not tested or undocumented yet

**Note: Non-PV inverters are BETA! The functionality will be limited** (due to limited understanding of Victrons/Venus's behavior).

The difference between the two is that the first one (com.victronenergy.pvinverter) is used as a PV inverter connected to PV and the grid (like a Fronius or SMA inverter).
The second one (com.victronenergy.inverter) is used for a battery inverter like a Victron AC inverter and is - from Victron's view - not connected to the grid.
For more Information about non-PV inverters, see this [Issue #42](https://github.com/henne49/dbus-opendtu/issues/42).
Also, please note the use case about non-PV inverters below.

It is possible that other servicenames are supported, but they have not been tested by us. If you have a device with a different servicename, please open an issue. Any help or research is welcome and appreciated.

### Videos how to install

Here are some videos on how to install and use the script. They are in German, but you can use subtitles and auto-translate to your language.
_(Don't be confused that the config they used is not the up-to-date.)_

- <https://youtu.be/PpjCz33pGkk> Meine Energiewende
- <https://youtu.be/UNuIOa72eP4> Schatten PV

### Use Cases

In this section we describe some use cases and how to configure the script for them.

#### **Use case 1: Use a PV inverter**

In order to use a PV inverter, you need to know the IP address of the DTU (in my case Ahoy) and the servicename of the PV-Inverter. The servicename is `com.victronenergy.pvinverter`.

A Basic configuration could look like this:

```ini
[DEFAULT]
# Which DTU to be used ahoy, opendtu, template
DTU=ahoy

#Possible Options for Log Level: CRITICAL, ERROR, WARNING, INFO, DEBUG, NOTSET
#To keep current log small use ERROR or CRITICAL
Logging=ERROR

#IP of Device to query <-- THIS IS THE IP OF THE DTU
Host=192.168.1.74

### Ahoy Inverter
# AcPosition 0=AC input 1; 1=AC output; 2=AC output 2
# 1st inverter
[INVERTER0]
Phase=L1
DeviceInstance=34
AcPosition=0
```

The result will be that the first inverter is shown in the Remote Console of Venus OS.

![Remote Console](./img/ahoy-as-pv-inverter.png)

#### **Use case 2: Use a battery inverter**

**NOTE: BETA - Victron never intended to use a Non-PV inverter (besides Multiplus, Quattro, etc.) to be connected to the existing grid directly (Grid synchronization).**

In order to use a battery inverter, you need to know the IP address of the DTU (in my case Ahoy) and the servicename of the battery inverter. The servicename is `com.victronenergy.inverter`.

The term battery inverter is used for a device that is connected to the grid and can discharge a battery. This is different from a PV inverter, which is only connected to PV-Modules and feeds in energy.

You might want to use a battery inverter to use a battery to store energy from an MPPT charger / AC charger etc. and use it later.

A Basic configuration could look like this:

```ini
[DEFAULT]
# Which DTU to be used ahoy, opendtu, template
DTU=ahoy

#Possible Options for Log Level: CRITICAL, ERROR, WARNING, INFO, DEBUG, NOTSET
#To keep current log small use ERROR or CRITICAL
Logging=ERROR

#IP of Device to query <-- THIS IS THE IP OF THE DTU
Host=192.168.1.74

### Ahoy Inverter
# AcPosition 0=AC input 1; 1=AC output; 2=AC output 2
# 1st inverter
[INVERTER0]
Phase=L1
DeviceInstance=34
AcPosition=0
Servicename=com.victronenergy.inverter
```

The Result looks like this:

![Battery-Inverter](./img/ahoy-as-inverter.png)

---

## Usage

These are some useful commands which help to use the script or to debug.

### Check if the script is running

`svstat /service/dbus-opendtu` show if the service (our script) is running. If the number of seconds shown is low, it is probably restarting and you should look into `/var/log/dbus-opendtu/current` by using e.g. `tail -f /var/log/dbus-opendtu/current | tai64nlocal`.

### How to debug

`dbus-spy` show all DBus values interactively.

This is useful to check if the script is running and sending values to Venus OS.

### How to install

`/data/dbus-opendtu/install.sh` installs the service persistently (see above).

### How to restart

`/data/dbus-opendtu/restart.sh` restarts the service - e.g. after a config.ini change.

### How to uninstall

`/data/dbus-opendtu/uninstall.sh` stops the service and prevents it from being restarted after a reboot.

If you want to remove the service completely, you can do so by running `rm -r /data/dbus-opendtu`.

---

## How does it work

The script is inspired by @fabian-lauer dbus-shelly-3em-smartmeter implementation. So what is the script doing:

- Running as a service
- Connecting to DBus of the Venus OS `com.victronenergy.pvinverter.http_{DeviceInstanceID_from_config}`
- After successful DBus connection, OpenDTU (resp. Ahoy) is accessed via REST-API - simply the `/status` (resp. `api/live`) is called which returns a JSON with all details.
  - A sample JSON file from OpenDTU can be found [here](docs/OpenDTU.json).
  - A sample JSON file from Ahoy can be found [here](docs/ahoy_0.6.9_live.json)
- Serial/devicename is taken from the response as device serial
- Paths are added to the DBus with default value 0 - including some settings like name etc.
- After that, a "loop" is started which pulls OpenDTU/AhoyDTU data every 5s (configurable) from the REST-API and updates the values in the DBus, for ESP 8266 based ahoy systems we even pull data only every 10seconds.

Thats it 😄

### Pictures

<img src="img/overview.png" width="400" /> <img src="img/devicelist.png" width="400" />
<img src="img/device.png" width="400" /> <img src="img/devicedetails.png" width="400" />

---

## ESS Feed-in Control (zero feed-in)

**What it does:** Venus OS can now control how much your Hoymiles inverters produce. This is more than a fixed power cap. It works like the zero feed-in support for Fronius inverters: when the ESS limits grid feed-in, Venus OS keeps adjusting the inverter's output in real time. Your house loads and the battery still get as much PV power as they can use, and only the surplus that would go to the grid gets cut. Without this feature, Hoymiles inverters are "unmanaged" PV inverters for Venus OS: they always feed in at full power and cannot be curtailed.

**How to activate it:**

1. Use `DTU=opendtu`, configure the inverter with `Servicename=com.victronenergy.pvinverter` and set `EnablePowerLimit=1` in the `[DEFAULT]` section of `config.ini`. All three are required; it is not available for Ahoy or template devices.
2. OpenDTU only accepts limit changes from authenticated users. Set `Username` (usually `admin`) and `Password` in `config.ini` to the OpenDTU admin credentials. Reading the status pages can stay unauthenticated (see [Security settings in OpenDTU](#security-settings-in-opendtu)).
3. In Venus OS, go to *Settings → ESS → Grid feed-in* and enable *AC-coupled PV – feed in excess* and *Limit system feed-in*. Then set *Maximum feed-in* (e.g. 0 W for zero feed-in). *Feed-in limiting active* should then show *Yes*.

> [!IMPORTANT]
> Leaving `Servicename` out (or commenting it) does **not** disable the feature: `com.victronenergy.pvinverter` is the default service name. Turning it off means `EnablePowerLimit=0`.

> [!IMPORTANT]
> **Upgrading from 2.2.x:** if you already rely on the limiter, add `EnablePowerLimit=1` to `[DEFAULT]` after updating. Without it the inverters are unmanaged again and feed in at full power, no matter what the ESS asks for.

> [!NOTE]
> **When the ESS limits, the grid setpoint loses.** While feed-in limiting is active (AC-coupled PV feed-in excess disabled, or a maximum feed-in set), a negative grid setpoint cannot be held: 0 W is the minimum the Hoymiles inverter can be limited to, and the limiter overshoots.

**How it works:**

- At startup the service reads `/api/limit/status` from OpenDTU and publishes the inverter's rated power as `/Ac/MaxPower` and its current limit (in watts) as `/Ac/PowerLimit` on DBus.
- When the ESS wants less (or more) PV power, Venus OS writes a new value to `/Ac/PowerLimit`. The service sends it to OpenDTU (`POST /api/limit/config`) as an absolute, **non-persistent** limit: the inverter's flash memory is not worn out by frequent changes, and the inverter goes back to its stored limit after a restart. Values above `/Ac/MaxPower` are clamped. Negative or non-numeric values are rejected.
- The service then waits briefly until the inverter confirms the new limit, mirroring OpenDTU's `limit_set_status` to `/StatusCode`: `Ok` → Running, a failed/rejected limit → Error.
- With several inverters behind one OpenDTU, each inverter is a separate DBus service and gets its own limit.
- **Turning it off:** set `EnablePowerLimit=0` (or delete the key) and restart the service. The inverters are then unmanaged again and always feed in at full power.

> [!NOTE]
> Hoymiles inverters take a few seconds to apply a new limit, so control is slower than with a Fronius inverter. Expect short overshoots of grid feed-in when loads change suddenly.

---

## Tested Devices

The code allows you to query either an Ahoy or OpenDTU Device, plus multiple template based (PV) Inverter in a single script.

Following combinations are possible:

- Use one or more devices configured via template configuration
- Use a OpenDTU device
- Use a AhoyDTU device
- Use either a OpenDTU or a AhoyDTU device and one or more template devices.

Tested examples for template devices:

- Tasmota unauthenticated
- Shelly 1 PM authenticated/unauthenticated
- Shelly Plus 1 PM unathenticated

All [configuration](#configuration) is done via config.ini. Examples are commented in config.ini

---

## Frequently asked questions

Frequently asked questions:

- **Can I use multiple instances?** - YES, but limit the usage to a minimal level and check the stability of your system for free space on your device and load. Also remeber, that templates can be queried together with a single dtu, no need for another instance.
- **Do I need multiple instances to query a DTU and templates?** - NO, templates can be queried together with a single dtu, no need for another instance. But limit the usage of templates and check the stability of your system.

---

## Troubleshooting

Please open a new issue on github, only here we can work on your problem in a structured way: <https://github.com/henne49/dbus-opendtu/issues/new/choose>

⚠️ **Change the Logging Parameter under DEFAULT in /data/dbus-opendtu/config.ini to Logging = DEBUG, please revert back to ERROR or CRITICAL, once debugging and troubleshooting is complete.**

Rerun the script and share the log file current.log use the following command to generate human readable timestamps. We require this to start any troubleshooting.

```
cat /var/log/dbus-opendtu/current | tai64nlocal > current.log
```

Please provide the config.ini and JSON file and upload to the github issues, you can download the JSON file using your browser or using a commandline like tool like curl

| Type of DTU          | URL                                                                 |
| -------------------- | ------------------------------------------------------------------- |
| OpenDTU              | <http://REPLACE_WITH_YOUR_IP_OR_HOSTNAME/api/livedata/status>       |
| Ahoy                 | <http://REPLACE_WITH_YOUR_IP_OR_HOSTNAME/api/live>                  |
| Template Tasmota     | <http://REPLACE_WITH_YOUR_IP_OR_HOSTNAME/cm?cmnd=STATUS+8>          |
| Template Shelly 1    | <http://REPLACE_WITH_YOUR_IP_OR_HOSTNAME/status>                    |
| Template Shelly Plus | <http://REPLACE_WITH_YOUR_IP_OR_HOSTNAME/rpc/Switch.GetStatus?id=0> |
| Template Your Own    | You will know best                                                  |

OpenDTU Curl example which uses jq to make the output pretty:

```bash
curl http://REPLACE_WITH_YOUR_IP_OR_HOSTNAME/api/livedata/status | jq > export.json
```

also describe the problem as best as you can.

Please also show, what you can see in Venus OS and VRM Portal, as the source of truth is Venus OS and not VRM.

### Security settings in OpenDTU

For openDTU, you can use authentication for the web Interface, but allow access to the status page unauthenticated. For this please use the settings like below.

![OpenDTU Security](img/opendtu-security.png)

---

## Inspiration

Idea is inspired on @fabian-lauer & @vikt0rm project linked below.
This project is my first on GitHub and with the Victron Venus OS, so I took some ideas and approaches from the following projects - many thanks for sharing the knowledge:

- [dbus-shelly-3em-smartmeter](https://github.com/fabian-lauer/dbus-shelly-3em-smartmeter)
- [shelly-api-docs](https://shelly-api-docs.shelly.cloud/gen1/#shelly1-shelly1pm)
- [Victron Wiki](https://github.com/victronenergy/venus/wiki/dbus#pv-inverters)
- [dbus-shelly-1pm-pvinverter](https://github.com/vikt0rm/dbus-shelly-1pm-pvinverter)
- [OpenDTU](https://github.com/tbnobody/OpenDTU)
- [OpenDTU Web-API Docs](https://github.com/tbnobody/OpenDTU/blob/master/docs/Web-API.md)
- [AhoyDTU](https://ahoydtu.de/)
- [AhoyDTU git](https://github.com/lumapu/ahoy)

---

## Further reading

If you like to read more about the Venus OS and the DBus, please check the following links and sites.

### used Documentation

- [DBus paths for Victron namespace](https://github.com/victronenergy/venus/wiki/dbus#pv-inverters)
- [DBus API from Victron](https://github.com/victronenergy/venus/wiki/dbus-api)
- [How to get root access on GX device/Venus OS](https://www.victronenergy.com/live/ccgx:root_access)
- [OpenDTU Web-API](https://github.com/tbnobody/OpenDTU/blob/master/docs/Web-API.md)

### Discussions on the web

This module/repository has been posted on the following threads:

- [Community Victronenergy](https://community.victronenergy.com/questions/169076/opendtu-as-pv-inverter-in-venusos.html)
