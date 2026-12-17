
# Linux Audio — PipeWire, wpctl and pactl

## Mental model

Audio playback layers:

Apps → PipeWire → ALSA → Hardware

Audio management:

- wpctl → PipeWire/WirePlumber
- pactl → PulseAudio or pipewire-pulse

Audio components:

- ALSA: Linux kernel audio interface.
- PipeWire: Modern audio and multimedia server.
- WirePlumber: PipeWire session and device manager.
- pipewire-pulse: PulseAudio compatibility layer.
- wpctl: Native WirePlumber command-line control tool.
- pactl: PulseAudio-compatible command-line control tool.

Neither wpctl nor pactl depends on the window manager.
Both work in Wayland, X11 and TTY environments.

## Install PipeWire

```bash
sudo apt update
sudo apt install pipewire wireplumber pipewire-pulse alsa-utils alsa-ucm-conf
```

Optional: install pactl for PulseAudio compatibility tools.

```bash
sudo apt install pulseaudio-utils
```

## Start audio services

Minimal window manager setups may require manually
starting audio services.

```bash
systemctl --user start pipewire
systemctl --user start wireplumber
systemctl --user start pipewire-pulse
```

## wpctl — Native PipeWire audio control

wpctl is included with WirePlumber and does not
require a separate installation.

### Check audio server status

```bash
wpctl status
```

Important sections:

- Devices: Physical audio devices.
- Sinks: Audio outputs (speakers, headphones).
- Sources: Audio inputs (microphones).
- Streams: Applications connected to PipeWire.
- Asterisk (*): Default device.

Example output:

```text
Audio
 ├─ Devices:
 │      59. Built-in Audio [alsa]
 ├─ Sinks:
 │  *   60. Built-in Audio Analog Stereo [vol: 0.40]
 ├─ Sources:
 │  *   61. Built-in Audio Analog Stereo [vol: 1.00]
 └─ Streams:
        64. Firefox
```

Volume is represented as a decimal:

- 0.00 = 0%
- 0.50 = 50%
- 1.00 = 100%

### Inspect a device

```bash
wpctl inspect ID
```

Example:

```bash
wpctl inspect 59
```

Device IDs can change after restarting services.

### Set default audio output

```bash
wpctl set-default ID
```

Example:

```bash
wpctl set-default 60
```

### Get current volume

```bash
wpctl get-volume @DEFAULT_AUDIO_SINK@
```

### Set volume

```bash
wpctl set-volume @DEFAULT_AUDIO_SINK@ 50%
```

### Increase volume

```bash
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%+
```

### Increase volume with a 100% limit

```bash
wpctl set-volume -l 1.0 @DEFAULT_AUDIO_SINK@ 5%+
```

### Decrease volume

```bash
wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-
```

### Toggle speaker mute

```bash
wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle
```

### Toggle microphone mute

```bash
wpctl set-mute @DEFAULT_AUDIO_SOURCE@ toggle
```

### Set microphone volume

```bash
wpctl set-volume @DEFAULT_AUDIO_SOURCE@ 50%
```

## pactl — PulseAudio-compatible audio control

pactl communicates with PulseAudio or PipeWire
through the pipewire-pulse compatibility layer.

### Check audio server status

```bash
pactl info
```

Example output:

```text
Server Name: PulseAudio (on PipeWire)
Default Sink: alsa_output.pci-0000_00_1f.3.analog-stereo
```

### List audio outputs

```bash
pactl list short sinks
```

### List audio inputs

```bash
pactl list short sources
```

### Set default audio output

```bash
pactl set-default-sink NAME
```

Example:

```bash
pactl set-default-sink alsa_output.pci-0000_00_1f.3.analog-stereo
```

### Set volume

```bash
pactl set-sink-volume @DEFAULT_SINK@ 50%
```

### Increase volume

```bash
pactl set-sink-volume @DEFAULT_SINK@ +5%
```

### Decrease volume

```bash
pactl set-sink-volume @DEFAULT_SINK@ -5%
```

### Toggle mute

```bash
pactl set-sink-mute @DEFAULT_SINK@ toggle
```

## Sway audio keybindings

Add to ~/.config/sway/config:

```ini
# Increase volume (maximum 100%)
bindsym XF86AudioRaiseVolume exec wpctl set-volume -l 1.0 @DEFAULT_AUDIO_SINK@ 5%+

# Decrease volume
bindsym XF86AudioLowerVolume exec wpctl set-volume @DEFAULT_AUDIO_SINK@ 5%-

# Toggle speaker mute
bindsym XF86AudioMute exec wpctl set-mute @DEFAULT_AUDIO_SINK@ toggle

# Toggle microphone mute
bindsym XF86AudioMicMute exec wpctl set-mute @DEFAULT_AUDIO_SOURCE@ toggle
```

Reload Sway configuration:

```bash
swaymsg reload
```

## Audio troubleshooting

### Check audio services

```bash
systemctl --user status pipewire wireplumber pipewire-pulse
```

### Restart audio services

```bash
systemctl --user restart pipewire pipewire-pulse wireplumber
```

### Check physical audio playback devices

```bash
aplay -l
```

### Check detected sound cards

```bash
cat /proc/asound/cards
```

### Open ALSA volume mixer

```bash
alsamixer
```

### Check device permissions

```bash
ls -l /dev/snd/
id
```

### Check service logs

```bash
journalctl --user -u pipewire -b -n 50 --no-pager
```

```bash
journalctl --user -u wireplumber -b -n 50 --no-pager
```

### Dummy Output

If wpctl status displays Dummy Output, PipeWire
does not currently have a usable physical audio output.

Check whether another process is occupying the
audio hardware:

```bash
sudo fuser -v /dev/snd/*
```

If fuser is missing:

```bash
sudo apt install psmisc
```

Example:

```text
/dev/snd/pcmC0D0p: jose 3797 F...m firefox-esr
```

This indicates Firefox is accessing the ALSA
playback device directly.

A possible solution:

1. Completely close Firefox.
2. Restart PipeWire and WirePlumber.
3. Reopen Firefox.
4. Verify that Firefox appears under Streams.

```bash
wpctl status
```

### Check for a competing PulseAudio server

```bash
pgrep -a pulseaudio
```

### Command not found

If pactl is missing:

```bash
sudo apt install pulseaudio-utils
```

If wpctl is missing:

```bash
sudo apt install wireplumber
```

## Preferred audio control tool

Use wpctl for native PipeWire/WirePlumber control.

Use pactl for PulseAudio compatibility, existing
scripts and PulseAudio-specific functionality.

Keep pipewire-pulse installed even if pactl is
not used, because applications may depend on the
PulseAudio protocol.

