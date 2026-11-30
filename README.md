# little-bits-droid
Bluetooth controller for little bits droid r2d2

This is an updated Claude coded version of the little bits Star Wars r2d2 droid that no longer has the app supported.  All credit to Meetar:

https://github.com/meetar/littlebits-r2d2-controls/tree/main


How to install:

- on your PC or whatever device you're using (I'm on windows desktop)
- download this repo
- unzip
- turn on your droid bluetooth central hub
- open the index.html page in your chrome browser
- press connect, select the control hub and PAIR
- test the sounds
- use joystick to test left right on the steering motor
- use joystick to test back and forth on the drive motor

If the steering motor goes left and right continuously, move the little switch on the green controller module to steer and NOT on swing.

If **Connect** says the browser has no Web Bluetooth when opened straight from the file, serve the folder from localhost instead and open <http://localhost:8013> in Chrome or Edge:

```
python -m http.server 8013 --bind 127.0.0.1
```

(run that from inside the downloaded folder.) Firefox has no Web Bluetooth. On an iPad, use the Bluefy browser.

## Why it was misbehaving

### Steering sweeps left/right nonstop: check the hardware first
The littleBits **servo** bit has a small **SWING / TURN** switch. In **SWING** mode the servo sweeps back and forth by itself, whatever the hub sends. Set it to **TURN** (steer).

### Drive only partly works
1. **DC motor switch.** The motor bit has a 3-position direction switch. For forward and reverse from one signal it has to be in the **middle (variable / bidirectional)** position. In a fixed CW/CCW position the motor goes only one way, and "stop" turns into "half speed".
2. **Dropped commands (software).** Interface 6 fired off writes without waiting for the previous one to finish. The hub then answered "GATT operation already in progress" and the code silently ignored those errors, **including STOP commands**. The new controller keeps exactly one write in flight, always sends the newest value for each motor, puts STOP ahead of everything else, and repeats it a few times.
3. **Broken e-brake.** `Date.now - lastRan` (missing `()`) is always `NaN`, and the check only ran once anyway. It never fired.
4. **Coarse, odd mapping.** Only the 32 steering and 62 drive values that were captured could be sent. The joystick angle was mixed into steering, and steering locked straight when reversing.
5. **Duplicate `"startup"` key.** In the sounds object the second key overwrote the first, so sound `0x0E` had no button.
6. **Low battery.** Sounds keep working long after the motors run short of power. Try fresh batteries before anything else.

## The protocol, cracked

Every one of the 402 packets captured in the original repo fits this format:

| Packet | Bytes |
|---|---|
| Output (motor/servo) | `14 02 <port> <value> <crcHi> <crcLo>` |
| Sound | `1E 01 <soundId> <crcHi> <crcLo>` |

`crc = CRC-16(poly 0x1021, init 0, no reflection)` over the leading bytes, then XOR with `0xA239` for outputs or `0x8AA3` for sounds.

- Port `1` is the steering servo, port `2` is the drive motor, and port `0` is the hub's other output.
- `value` is the littleBits signal level from 0 to 255. Captured defaults:
  - steering: `0xFC` left, `0x96` center, `0x00` right
  - drive: `0xFF` forward, `0x89` stop, `0x07` back
- Since we can compute the checksum, the controller can now send **any** value (smooth, full resolution) and any sound ID. The sound IDs that aren't in the original list show up as dashed **?** buttons you can try.

## Features
- Touch/mouse joystick using pointer capture, so the stick can't get stuck: X steers, Y drives.
- Keyboard: `W A S D` or the arrow keys. `Space`/`Esc` is STOP. `1`–`9` play sounds. `R` starts and stops recording.
- Gamepad (Xbox etc.): left stick Y or the triggers drive, either stick X steers, `A/B/X/Y` play sounds, `Start`/`Back` is STOP.
- A speed-limit slider (kid mode), plus deadzone and expo for fine control near center.
- **Calibration** saved in the browser: steering left/center/right, drive fwd/stop/back, motor start threshold, invert and swap-port options, each with a **test** button.
- Safety stop when the tab is hidden, on disconnect, or when you press STOP. Auto-reconnects after a dropout.
- Debug log and a raw command box: hex like `140202897BCC`, `m <port> <value>`, or `s <hexId>`.

## Dance floor

**Preset dances.** Tap a dance to play it, and tap it again to stop. It glows green while it plays.

| Dance | Length | Notes |
|---|---|---|
| 💃 Happy Wiggle | 5 s | Wiggles the steering, shimmies forward and back, ends with "I love you". Stays in place. |
| 🕺 Shimmy Shake | 5 s | Quick back-and-forth with the steering swinging. Stays in place. |
| 🪩 Disco Sweep | 8 s | Steering sweeps slowly from side to side while rolling forward, then back. |
| 😢 Sad Shuffle | 8 s | Slow, sad reverse with a droopy head-shake. |
| ⚡ Zig-Zag Parade | 11 s | Zig-zags forward, then back. **Needs floor space.** |
| 🌀 Spin Out | 7 s | Full-lock circles one way, then the other. **Needs the most floor space.** |

**Record and replay.** Press **● Record** (or `R`), then drive with the joystick, keyboard or gamepad and play sounds. Press **Stop** and it's saved as "Recording 1", "Recording 2" and so on. Press a recording to replay it exactly. ✎ renames it, ✕ deletes it. Recordings are saved in this browser and can be up to 3 minutes long. You can record without being connected, to practise.

- Grabbing the joystick, pressing a drive key, moving the gamepad, or pressing STOP immediately stops a dance or replay and gives you control back.
- Dances and replays still respect the **Speed limit** slider, so turn it up for livelier moves.
- With no sensors, every move runs on timing alone. The droid will drift a little depending on the battery and the floor surface.

## Tuning tips
1. Steering not straight? Nudge **Steer center** until the wheel points straight.
2. Wheel creeps or hums at rest? Adjust **Drive stop**. The test button holds the value for 3 seconds so you can watch.
3. Small stick movements do nothing? Raise **Motor start step**. Too jumpy? Lower it, or raise **expo**.
