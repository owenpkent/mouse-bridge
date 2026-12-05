# Hardware test procedure (Pico 2 W)

First bring-up of the bridge on real hardware. Work through it in order, with [mouse-test.html](mouse-test.html) open in Chrome on the test computer: it lights up buttons and scroll, times stuck clicks and hot swaps, reads the serial log, and copies a finished [mouse report](https://github.com/owenpkent/mouse-bridge/issues/new?template=mouse-report.yml). The numbered open questions refer to [TODO.md](../TODO.md).

## You need

- Pico 2 W and a micro-USB **data** cable
- The Bluetooth mouse, charged, and its manual (how to enter pairing mode)
- A second computer, for the hot-swap check
- Tape or a clip to hold a mouse button down, and a closed metal tin (a cookie tin works) for the out-of-range test
- Firmware from the latest `build` run on `main` under [Actions](https://github.com/owenpkent/mouse-bridge/actions/workflows/build.yml): `mouse_bridge-rpipico2w-debug.uf2` and `mouse_bridge-rpipico2w.uf2`.

Note the commit of that run (shown on the run page). The release UF2 from v0.1.0 is older than `main`.

### Building firmware yourself

Run artifacts expire after 7 days, and the config flags in step 3 need a fresh build. **Run workflow** on the main repository needs write access, so if you are not a maintainer use a fork:

1. Fork the repository on GitHub.
2. In the fork, open the **Actions** tab and enable workflows.
3. Open the `build` workflow, click **Run workflow**, tick any flags, and download the UF2 from the finished run.

## 1. Flash the debug build

1. Hold BOOTSEL on the Pico while plugging it in. A drive called `RP2350` appears.
2. Drag `mouse_bridge-rpipico2w-debug.uf2` onto it. The drive disappears and the Pico reboots.
3. In the test page, click **Connect serial** and pick the Pico's port. **Pass:** `Pairing: scanning 5 s` appears again every few seconds.

The LED is not a reliable check yet: it holds still during each 5 s scan, so in pairing mode it changes only between scans. It blinks fast only while connecting to a mouse.

No serial port, or no scan lines: note it, then try the release UF2 to tell a firmware fault from a debug-build one.

When the Pico is replugged later, the page reopens the log by itself if the browser can tell it is the same port. Otherwise the status asks you to click **Connect serial** and pick the Pico again; do that before going on, so the log covers what happens next. (The browser cannot tell two Picos apart, so the page asks rather than guess.)

## 2. Pair

1. Put the mouse in pairing mode.
2. Watch the log: the mouse should be listed with `<- pointing device`, then `Connecting to`, then `Paired and saved`. The LED goes solid.

- Listed but **not** marked as a pointing device: copy its `cod=` value (question 3).
- Not listed at all: it may be BLE-only. The bridge needs Bluetooth Classic.
- Connect fails repeatedly: copy the log.

## 3. Function check

In the test page, with the Bluetooth mouse:

- **Movement**: draw in the movement pad. Check more than the happy path: very slow movements (single-pixel steps must not be lost), fast flicks (no jumps), and rapid direction changes (no lag or overshoot).
- **Buttons**: left, right, middle, back, forward each light the right tile. Left lighting **Right** means question 2: set `BUTTON_INDEX_BASE`.
- **Wheel**: roll away from you, the page should say UP. Backwards means question 5: set `WHEEL_INVERT`.
- **Drag and double-click**: drag the box, double-click the target. Hold a drag for 30 s without moving: it must not drop.

A wrong button or scroll direction can be fixed without a toolchain: build with the flag ticked (see [Building firmware yourself](#building-firmware-yourself)) and flash the new UF2.

## 4. Reconnect (question 1)

None of these may need the mouse's pairing mode. Move or click the mouse to wake it.

1. **Pico power cycle**: unplug the Pico and plug it back in. Pass: LED slow blink, then solid, and the cursor works. Do it three times.
2. **Mouse power cycle**: turn the mouse off and on with the Pico plugged in. Pass: LED slow blink while it is off, then solid, and the cursor works.
3. **Mouse sleep**: leave the mouse idle 15 minutes, then click. Pass: the cursor works again. If the mouse kept the link while asleep, the LED stays solid throughout; slow blink only appears if the link dropped.

If a case only recovers after pairing mode, copy the log, including the lines after the last `--- Pico reconnected` marker (the page adds one whether the log reopens by itself or you pick the Pico again): the reconnect approach needs changing.

## 5. Hot swap (question 4)

The time that matters is from plugging into a computer to a working cursor on that computer. Measure it on the test computer as the destination. The page is armed while the bridge still works, so the bridged mouse can be your only pointer:

1. With the Pico plugged into the test computer, leave the pointer over the page and click one of the **Arm** buttons in the **Hot-swap stopwatch**. Pick a delay long enough for the round trip: 1 or 2 min is usually right. The debug build alone can spend 3 s at boot waiting for a serial connection.
2. Unplug the Pico and plug it into the second computer. Pass: it works there with no driver prompt and no pairing. Optional: check it also works at a BIOS or login screen.
3. Unplug it and come back. Short ticks count down the last 3 s; at the long beep (PLUG IN NOW) plug it into the test computer and keep moving the Bluetooth mouse. The first movement stops the clock.
4. Do this three times. The times include your reaction to the beep. If you were late back, click **Remove** on that row.

With another pointer on the test computer you can skip the long delay: do step 2 first, come back holding the unplugged Pico, then click **Arm, 3 s** with that pointer and plug in at the beep.

## 6. Stuck click (question 6)

1. In the page's hold timer panel, click **Arm: power-off trial**, move the pointer onto the big timer numbers (presses over buttons are ignored), then tape the left button down. The timer starts.
2. At 5.00 s the page beeps and shows CUT THE LINK NOW: **turn the mouse off**. The "after cut" column is how long the computer kept the button held, plus your reaction time. Under a second plus reaction if the mouse disconnects cleanly when switched off; up to about 20 s if it just goes dead.
3. Turn the mouse back on, let it reconnect, remove the tape.
4. Click **Arm: tin trial**, move onto the timer numbers again, tape the button down, and at the cue **shut the mouse in the metal tin**. Expect up to about 20 s (the Bluetooth supervision timeout). Remove the tape afterwards.

Only armed trials are logged, so the 30 s drag in step 3 does not count. Anything near 20 s on the tin test is the known limit, not a failure, but note it.

## 7. Release build

The release build has no serial log, so pass criteria here are the LED and the cursor.

1. Flash `mouse_bridge-rpipico2w.uf2` the same way (BOOTSEL, drag).
2. It should reconnect to the saved mouse with no pairing: LED solid, cursor works. If it goes back to pairing, re-pair and note that flashing erased the pairing.
3. Repeat step 3 quickly.

## 8. Forget and re-pair (release build)

1. Hold BOOTSEL for 3 seconds with the Pico running. The LED flickers and the Pico restarts in pairing mode.
2. Put the mouse in pairing mode. Pass: within about 30 s the LED goes solid and the cursor works.

## 9. Report

In the test page, tick the checklist, fill in mouse model and firmware commit, click **Copy report**, and paste it into a new [mouse report](https://github.com/owenpkent/mouse-bridge/issues/new?template=mouse-report.yml). Then tick the matching items in [TODO.md](../TODO.md).

Pairing scans log every discoverable Bluetooth device nearby (phones, headphones, neighbors' devices). The report removes their names and replaces addresses with `dev1`, `dev2` and so on, keeping device class, signal strength and connection results. **Copy log** copies the raw log, so don't post that one. Read the report once before posting either way.

## Results

One row per session, so the status in [project-summary.md](project-summary.md) can say what was verified and when.

| Date | Board | Firmware commit | Mouse | Result | Notes |
|---|---|---|---|---|---|
| | | | | | |
