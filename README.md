# Bluetooth Audio Setup with PulseAudio / PipeWire (Amazon Echo Example)

This document outlines how to install Bluetooth audio support, detect an Amazon Echo device, identify PulseAudio/PipeWire sinks and sources, and force a default Bluetooth audio device using a script or cron job.

---

## 1. Install Required Packages

Install Bluetooth and PulseAudio Bluetooth support:

```bash
apt install bluez bluez-tools pulseaudio-module-bluetooth
```

---

## 2. Scan for the Echo Bluetooth Device

Scan for Bluetooth devices and announce when the Echo is found:

```bash
bluetoothctl scan on | grep Echo -m 1 | head -1; espeak "Found the echo device"
```

---

## 3. List Audio Devices (PulseAudio / PipeWire)

Identify available audio **outputs (sinks)** and **inputs (sources)**.

### List Output Devices (Sinks)

```bash
pactl list short sinks
```

Example output:

```text
47  alsa_output.pci-0000_00_1f.3.analog-stereo      PipeWire  s32le 2ch 48000Hz  SUSPENDED
61  bluez_output.98_22_6E_C3_71_61.1                PipeWire  s16le 2ch 48000Hz  SUSPENDED
```

In this example:

* `alsa_output...` is the onboard or USB audio interface (e.g., Behringer USB)
* `bluez_output...` is the Amazon Echo Bluetooth speaker

---

### List Input Devices (Sources)

```bash
pactl list short sources
```

Example output:

```text
47  alsa_output.pci-0000_00_1f.3.analog-stereo.monitor  PipeWire  s32le 2ch 48000Hz  IDLE
48  alsa_input.pci-0000_00_1f.3.analog-stereo          PipeWire  s32le 2ch 48000Hz  RUNNING
61  bluez_output.98_22_6E_C3_71_61.1.monitor            PipeWire  s16le 2ch 48000Hz  RUNNING
```

Notes:

* `.monitor` sources represent the audio being played through an output device
* Bluetooth speakers typically expose only a monitor source (no microphone input)

---

## 4. Set Default Audio Devices Manually

You can manually force PulseAudio/PipeWire to use a specific device:

```bash
pactl set-default-sink <device name>
pactl set-default-source <device name>
```

---

## 5. Create a Script to Force Default Audio

Create a script that sets the Amazon Echo as the default output and input.

### Create Script

```bash
nano /opt/set-default-audio.sh
```

### Script Contents

```bash
#!/bin/bash
# Forces PulseAudio/PipeWire to use the Bluetooth Echo device

pactl set-default-sink bluez_output.98_22_6E_C3_71_61.1
pactl set-default-source bluez_output.98_22_6E_C3_71_61.1.monitor
```

Make it executable:

```bash
chmod +x /opt/set-default-audio.sh
```

---

## 6. Automate with Cron (Optional)

To reapply audio defaults at boot or periodically (useful for Bluetooth reconnects), create a cron job:

```bash
crontab -e
```

Example (run at boot):

```text
@reboot /opt/set-default-audio.sh
```

---

## 7. References and Further Reading

* Add Alexa to Raspberry Pi
  [https://www.iotforall.com/how-add-alexa-raspberry-pi](https://www.iotforall.com/how-add-alexa-raspberry-pi)

* Ubuntu Echo Plus Bluetooth Speaker Workaround
  [https://manuelfedele.github.io/posts/ubuntu-echo-plus-alexa-workaround-bluetooth-speaker/](https://manuelfedele.github.io/posts/ubuntu-echo-plus-alexa-workaround-bluetooth-speaker/)

* Bluetooth + PulseAudio Setup Gist
  [https://gist.github.com/plembo/073587b2f8ed4e563e85684fe9b6039b](https://gist.github.com/plembo/073587b2f8ed4e563e85684fe9b6039b)

* Set Default Audio Output in Ubuntu
  [https://askubuntu.com/questions/1038490/how-do-you-set-a-default-audio-output-device-in-ubuntu](https://askubuntu.com/questions/1038490/how-do-you-set-a-default-audio-output-device-in-ubuntu)

* Ubuntu Bluetooth Speaker Not Used as Default
  [https://askubuntu.com/questions/1205930/ubuntu-connects-with-amazon-echo-as-bluetooth-speaker-not-treating-that-as-speak](https://askubuntu.com/questions/1205930/ubuntu-connects-with-amazon-echo-as-bluetooth-speaker-not-treating-that-as-speak)

---

## Notes

* Modern Ubuntu systems may use **PipeWire** instead of PulseAudio, but `pactl` commands still work.
* Bluetooth devices may disconnect or lose default status after sleep or reboot, making automation useful.
* Amazon Echo devices typically do **not** expose a usable microphone over Bluetooth.

