# Getting Started

## 1. Download Firmware

Go to the project Releases page and download `ramses_esp_esp32_c6.bin`.

## 2. Flash the Device

### Option A: In-Browser (No Install)

1. Open [Espressif's Web Flasher](https://espressif.github.io/esptool-js/)
2. Connect your ESP32-C6 via USB.
3. Click "Connect" and select the correct serial port (use Windows Device Manager to verify the COM port if needed).
4. Upload `ramses_esp_esp32_c6.bin`, and leave the offset as is. Click *Program*.

## 3. Initial Configuration

You configure runtime settings over a simple serial command interface.

The easiest way of doing this is via the browser. E.g., with [serialterminal](https://www.serialterminal.com/)

1. Open the page.
2. Click *Select Serial Port...* and choose the same port used for flashing.
3. Click *Connect*.

Commands are lowercase, arguments separated by spaces. Press Enter after each line. The device echoes status or OK/ERR responses.

### 3.1 Wi-Fi

Set SSID first, then password (order does not strictly matter but keeps things clear):

```text
wifi ssid <your_ssid>
wifi password <your_password>
wifi restart
```
*Note: I found that a restart of the wifi is necessary to save the wifi credentials.*

### 3.2 Time (SNTP) & Timezone

Reliable time is required before MQTT TLS / timestamps work properly.

```text
sntp server pool.ntp.org
timezone <tz_string>
```

Find supported timezone strings here: <https://github.com/IndaloTech/ramses_esp/wiki/Serial-Interface#wifi-configuration>

Example (Central Europe):

```text
timezone CET-1CEST,M3.5.0/02,M10.5.0/03
```

### 3.3 MQTT

If you use Home Assistant's Mosquitto add-on, create a dedicated user (e.g. `ramses`) first.

```text
mqtt broker mqtt://192.168.1.49:1883   # Replace with your broker IP/port
mqtt user <your_username>
mqtt password <your_password>
```

Optional root/topic customization (only if you know you need it):

```text
mqtt root RAMSES/GATEWAY
```

### 3.4 Reboot

Press the *EN* button on the device and reconnect to the terminal.

On reboot the device should:

1. Join Wi-Fi.
2. Connect to MQTT and begin publishing.