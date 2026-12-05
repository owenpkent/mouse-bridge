# Hardware test procedure (Pico 2 W)

First bring-up of the bridge on real hardware. Work through it in order, with [mouse-test.html](mouse-test.html) open in Chrome on the test computer: it lights up buttons and scroll, times holds and reconnects, reads the serial log, and copies a finished [mouse report](https://github.com/owenpkent/mouse-bridge/issues/new?template=mouse-report.yml). The numbered open questions refer to [TODO.md](../TODO.md).

## You need

- Pico 2 W and a micro-USB **data** cable
- The Bluetooth mouse, charged, and its manual (how to enter pairing mode)
- A second computer, for the hot-swap check
- Tape or a clip to hold a mouse button down, and a closed metal tin (a cookie tin works) for the out-of-range test
- Firmware from the latest `build` run on `main` under [Actions](https://github.com/owenpkent/mouse-bridge/actions/workflows/build.yml): `mouse_bridge-rpipico2w-debug.uf2` and `mouse_bridge-rpipico2w.uf2`. If the run is older than 7 days its files have expired: open the workflow and click **Run workflow**.

Note the commit of that run (shown on the run page). The release UF2 from v0.1.0 is older than `main`.

## 1. Flash the debug build

1. Hold BOOTSEL on the Pico while plugging it in. A drive called `RP2350` appears.
2. Drag `mouse_bridge-rpipico2w-debug.uf2` onto it. The drive disappears and the Pico reboots.
3. LED fast blink = pairing mode. In the test page, click **Connect serial** and pick the Pico's port. Lines like `Pairing: scanning 5 s` should appear every few seconds.

No fast blink, or no serial port: note it, then try the release UF2 to tell a firmware fault from a debug-build one.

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

A wrong button or scroll direction can be fixed without a toolchain: on the build workflow click **Run workflow**, tick the flag, and flash the new UF2.

## 4. Reconnect (question 1)

Each case should go LED slow blink, then solid, **without** putting the mouse in pairing mode. Move or click the mouse to wake it.

1. **Pico power cycle**: in the page click **Arm**, unplug the Pico, plug it back in, move the mouse. The page records the time from Arm to a working cursor, which includes the second or so it takes you to replug. Do it three times.
2. **Mouse power cycle**: turn the mouse off and on with the Pico plugged in.
3. **Mouse sleep**: leave the mouse idle 15 minutes, then click.

If a case only recovers after pairing mode, copy the log: the reconnect approach needs changing.

## 5. Hot swap (question 4)

Plug the Pico into the second computer. It should work with no driver prompt and no pairing. The reconnect times from step 4 are the hot-swap time (same thing: Pico boot plus reconnect). Optional: check it works at a BIOS or login screen.

## 6. Stuck click (question 6)

1. Tape the left button down over the page's hold timer panel. The timer starts.
2. When it passes 5.00 s, **turn the mouse off**. The page logs the hold, and the "after cut" column is how long the computer kept the button held. Under a second if the mouse disconnects cleanly when switched off; up to about 20 s if it just goes dead.
3. Repeat, but instead of turning it off, **shut the mouse in the metal tin**. Expect up to about 20 s (the Bluetooth supervision timeout). Remove the tape afterwards.

Anything near 20 s on the tin test is the known limit, not a failure, but note it.

## 7. Release build

1. Flash `mouse_bridge-rpipico2w.uf2` the same way (BOOTSEL, drag).
2. It should reconnect to the saved mouse with no pairing. If it goes back to pairing, re-pair and note that flashing erased the pairing.
3. Repeat step 3 quickly.

## 8. Forget and re-pair

Hold BOOTSEL for 3 seconds with the Pico running. The LED flickers and it returns to fast blink. Pair again as in step 2.

## 9. Report

In the test page, tick the checklist, fill in mouse model and firmware commit, click **Copy report**, and paste it into a new [mouse report](https://github.com/owenpkent/mouse-bridge/issues/new?template=mouse-report.yml). Then tick the matching items in [TODO.md](../TODO.md).

## Results

One row per session, so the status in [project-summary.md](project-summary.md) can say what was verified and when.

| Date | Board | Firmware commit | Mouse | Result | Notes |
|---|---|---|---|---|---|
| | | | | | |
