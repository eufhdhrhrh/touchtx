# TouchTX

Fly an ExpressLRS quad from your browser with **touch sticks or a game controller (PS5/DualSense, Xbox…)**, through your EdgeTX radio's USB port. Nothing to install on the radio and no model changes. Profiles live in your browser.

**Open it:** https://eufhdhrhrh.github.io/touchtx/

## How it works
EdgeTX's CLI command `serialpassthrough rfmod 0 <baud>` (the same one ExpressLRS Configurator uses to flash modules) connects the radio's USB serial port straight to its internal ELRS module. TouchTX then talks CRSF to the module itself: RC channel frames at ~250 Hz, the Model Match receiver number, and it reads link stats (LQ/RSSI) and battery telemetry back.

- Computer: Chrome / Edge (Web Serial). Android: Chrome (WebUSB). iOS can't use USB from the browser.
- Radio: EdgeTX with an **internal ExpressLRS** module and **USB-VCP = CLI** (the default on ELRS radios).
  RadioMaster Pocket, Zorro, Boxer, TX12 MKII, MT12, GX12, TX15, TX16S MKII/MK3 (ELRS versions).
- Channels: CH1-4 sticks (AETR by default), CH5 arm, CH6 SB, CH7 SC, CH8 SD, CH9 SE, CH10 S1.

## Safety
- Experimental. Props off for your first tries. Set up receiver and Betaflight failsafe.
- While connected, the radio's own sticks and switches do nothing.
- Control back to the radio: EdgeTX 2.12+ → tap Disconnect (TouchTX sends a serial BREAK). EdgeTX 2.11 and older → unplug USB.
  Keep the radio's own throttle down and arm switch off: it takes over when it gets control back.
- If the page stops sending (tab hidden, phone locked, crash, cable pulled), the ELRS module stops transmitting after ~1 s and the receiver fails safe.
- Arming needs throttle down. STOP / Space = throttle min + disarm. Controller disconnect = disarm.

Not affiliated with EdgeTX, ExpressLRS, Betaflight or any radio maker. Use at your own risk.
