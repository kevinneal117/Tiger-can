# Tiger CAN: phone tool for the 2018 Tiger 1200

A one-page tool (`index.html`) that talks to a Vgate iCar Pro Bluetooth 4.0 scanner and shows the Tiger's CAN bus on your phone. It only listens unless you turn sending on.

## Safety first

**Only send messages with the bike stationary: on its stand, engine off or idling.** The Tiger's ABS, throttle, dash and lights all talk on this bus, and a sent message can change what they do. Sending is off every time the page opens, needs a tick to turn on, and asks you to confirm the bike is on its stand before each send. The immobiliser messages (591, 602, 603 and 604) can never be sent from the page.

## What you need

- **The Vgate iCar Pro Bluetooth 4.0** you already own.
- **On an iPhone: the free Bluefy browser** from the App Store. Safari has no Bluetooth for web pages, and Bluefy does.
- **On Android:** Chrome, nothing to install.
- **The page on an https:// address.** Bluetooth only works for pages served over https. The easy free way is GitHub Pages (a public page). Open `index.html` on any computer and use **More > Try demo mode** to see it before hosting.

## Plug in

1. Take off the rider's seat. The 16-pin diagnostic plug is underneath.
2. Push the Vgate in, then turn the ignition on. The engine can stay off.
3. Don't pair the scanner in the iPhone's Bluetooth settings. The page connects to it itself.

## Use it

1. Open the page in Bluefy and tap **Connect**. Pick **IOS-Vlink** from the list. If it isn't there, use **More > Show every Bluetooth device**.
2. The page shows the scanner version and the battery voltage at the plug.
3. **Dash tab:** tap **Start watching** to see gear, RPM, speed and the neutral, side stand, fuel and engine lamps. **Ask the engine computer** reads standard engine values (coolant, throttle and so on). It tries the usual 11-bit OBD question first, then the 29-bit ways the Tiger's engine computer uses, and the note under the button says which one answered. Every reply goes in the log.
4. **Messages tab:** every message ID seen, its bytes, and how often it arrives. Bytes flash amber when they change.
   - To find what a handlebar button does: pick **Discover all IDs** on the Dash tab and let it run a minute. Then switch to **Cycle through every ID found**, take a snapshot, press the button, and tick **Show only messages that differ**. Changed bytes get a red outline.
5. **Log tab:** every line from the scanner with a timestamp. **Share log** opens the phone's share sheet with the log as a text file (or as text, or a download if the browser can't share). The Diag tab has Share log buttons too, next to Read details, under More checks and beside the item scan. Use **Add marker** before you press a button so you can find the moment later. The log keeps the whole ride; a three-hour ride is a few MB. If the phone pauses the page (screen off, another app, a call), the log gets a **PAUSED** line saying from when to when nothing could be logged.

6. **Diag tab:** **Read details and fault codes** asks the engine computer for its VIN, calibration (tune) ID, warning lamp state and stored and pending fault codes, using the standard OBD questions your bike answers. It also shows the battery voltage at the scanner and asks for the maker's own items (engine computer serial, tune number, calibration/build number, tune date, tune count) and the maker's fault code list (19 01 08 count, 19 02 08 list). If they don't answer the usual way, it asks them TigerTool's way: length byte written by hand (03 22 F1 8C), to D5 first, then D6. It only asks read questions: it never clears codes, writes or unlocks anything, and the page refuses any other question. It stops watching while it asks, then puts the scanner back on the bike bus. Everything it reads goes in the log as **DIAG** lines.
   - **Listen for tyre pressures** watches every message range in turn (600 to 6FF a little longer, where TigerTool hears the sensors), so a ride log catches the pressures wherever a keyless bike sends them. It only listens. Under **What the dash shows**, type the dash's front and rear readings at a stop and tap **Note the dash readings**: they go in the log, and the page lists messages whose bytes match those numbers as psi, kPa or bar in common scalings.
7. **More > Units:** Imperial (mph, miles, °F, psi) or Metric (km/h, km, °C, bar). The phone remembers the choice. The log always keeps the bike's own numbers.
8. **Diag > More checks, one at a time:** six read-only buttons. **Freeze frame** (engine readings saved with a fault code), **Oxygen sensor** (engine warm and idling), **Throttle balance** (engine idling; each cylinder's intake pressure for a minute, asked the way TigerTool does: 22 0133 status, then 0103, 0117, 0131), and **ABS fault codes** (the ABS's older K-line link, wake-up address 43, 13 40 FF for the unit and code count, then 13 40 00 for the list). **Dash details** asks the dash on 18 DA C1 F1 for its serial, odometer (22 A500) and service data (A000, A010), in the normal session with no unlocking; TigerTool unlocks the dash first, so some may come back locked. **Find the bike's computers** asks every 29-bit address (DA xx F1) for its VIN and serial, about a minute, and lists each computer that answers. Nothing clears codes, bleeds the ABS or writes. Tyre sensor IDs through the immobiliser (604) are left out: keyless bikes keep the tyre system in the chassis computer, and 591/602/603/604 are never sent.
9. **Diag > Item scan:** asks the engine computer, or another computer picked in the second list (the computer at C7, or any that Find the bike's computers turns up), for each of Triumph's own read items (22 01xx and 02xx, or F1xx, 00xx, or all) one at a time, about 25 per second, and lists every item that answers with its raw bytes. It sends read questions only, on 29-bit headers to the engine computer (DA D5 F1, DA D6 F1), to every engine computer (DB 33 F1), or to the picked computer (DA xx F1); never on 11-bit IDs. Refusals are counted, not listed. The answers go in the log as `# SCAN 22 xxxx from D6:` lines. **Find which ranges exist** asks xx00 to xx03 and xxFF for every first byte (1,280 questions, about a minute) and lists the ranges that answer or refuse with anything but 31; **One range I type in** then scans one of them in full. After a scan, **Watch what answered** reads the items that answered (the last scan's list is kept on the phone, so it works on the next visit without scanning again) again and again until you tap Stop watching (15 minutes at most) and puts the ones that change at the top, logged as `# WATCH` lines. Do one thing per run, for example push the back down and hold it, to find ride height. **Fast** watches only the chassis computer's E000 block (all 52 on/off states in one read) several times a second. **Switch test** (the first card on the Diag tab) picks one rider action, with the ones not found yet first (horn, kill switch, sidestand, pushing the back down, sitting on the bike, cruise, cancel, heated seat, screen) and the ones already decoded from the bike's messages marked known, then shows each step on screen with a countdown and says it aloud if the phone allows: stay still 10 s, do the action (hold it for the time shown), then undo it. It reads E000 fast throughout and reports what changed with the action, and what changed while you were still. The log gets `# TEST` marks for each step. The suspension tests (push the back down, sit on the bike, damping comfort/normal/sport) read the chassis computer's number blocks (E100, E300, E3FF, E200, E401-E403, EF00) instead of the on/off block, since ride height and damping are numbers. **Ride watch (suspension)** is for the automatic preload: tap it with the ignition off, switch on without starting the engine and keep the bike still until the suspension light stops flashing (the preload calibration sweep), then ride if you like; it reads the on/off block between every other question and one item from each chassis range, for up to 30 minutes. The chassis computer is at C7: it holds the semi-active suspension (TSAS) software and answers 22 F1xx.
10. **More > Known and suspected addresses:** every message ID found so far, grouped as switches and controls, lights and readings, likely but unconfirmed, not found yet, and diagnostic or never-sent addresses.

If the Bluetooth link drops or the scanner stops answering, the page reconnects to the same scanner by itself and carries on watching. The log gets a **LINK LOST** line when it drops and a **LINK BACK** line when it returns, so you can see exactly which stretch of the ride is missing. If your browser only allows reconnecting after a tap, the Connect button turns into **Reconnect**. In demo mode, **More** has two buttons that pretend the link drops, so you can watch this happen.

The scanner can't pass on the whole bus at once (it fills up and stops), so the page watches a few IDs at a time and switches between them. Fast changes can be missed between switches.

## Guided test

The **Guided test** card on the Dash tab finds out which messages a switch or lever changes. The page speaks each step through your phone's audio (so your helmet headset), counts down "3, 2, 1, now", and writes a STEP START line in the log at that moment and a STEP END line when you let go. The step is also shown in large text, in case a call or another app silences the page's voice.

- **Start riding steps:** tap it before you set off. After 15 quiet seconds it asks for the left turn signal, right turn signal, high beam, a few high beam flashes and cruise control, twice through, with quiet gaps between them. Only do a step when it's safe; skipping one is fine.
- **Start stopped steps:** only with the bike stopped, on its stand, ignition on. It covers the horn (skip it if it's late), hazards, clutch, both brakes (brake lights), the menu joystick, home button, mode button, heated grips, fog lights and screen. The mode step only needs the button pressed: the mode may not change on the home screen, and that's fine. It stops by itself if message 518 shows the bike moving.
- **Test one thing:** pick one item from the list and tap **Test this one**. It's 10 quiet seconds, that one step, then a few quiet seconds, about half a minute. Everything except cruise control works on the stand; cruise control is marked riding only. The list also has three items that aren't in the full stopped run: **Sidestand** (the bike on its centre stand or held upright), **Kill switch** (engine off), **Fog button** (four single presses, on, off, on, off, each stamped in the log, while the page watches 500 to 57F without a break so a short press isn't missed) and **Start button** (in neutral; the engine starts).
- **Stop the guided test** ends it at any point. Then save the log as usual.

While a guided test runs, the page watches the ID ranges it has already seen (2xx and 5xx on your bike) and checks one other range each round, so run **Discover all IDs** for a minute first. If the link drops mid-step, the page says so, waits for the scanner, and repeats that step.

## Message IDs

These were worked out by Tiger 800 and 900 owners. They are likely on the 1200 but **not confirmed**, so check them against your own dash.

| ID | What it carries | Confidence |
|---|---|---|
| 518 | Bytes 0-1: RPM x4. Bytes 2-3: speed in km/h x10 (low byte first) | Likely |
| 540 | Byte 0 top half: gear (0 = neutral). Bottom half: 1 fuel, 2 neutral lamp, 4 engine lamp, 8 side stand down | Likely |
| 208 | Front and rear wheel sensor counts, ABS and traction status, a counter | Likely |
| 591, 602, 603, 604 | Immobiliser and its diagnostic request and reply. Never sent | Known |
| 600 | Tyre pressures, byte 0 says which tyre (00 front, 10 rear), as TigerTool reads it. Not seen on this bike's diagnostic plug yet | Unconfirmed |
| 501 | Byte 0: buttons (01 joystick up, 02 down, 04 pressed in, 08 home, 10 mode). Byte 1: 04 left turn lamp lit, 08 right, 0C hazards, 10 fog lights on (stays set while they're on). Byte 3 dips when the high beam comes on (likely voltage). Byte 4 goes 09, 69, 49 with the heated grips | Seen on this bike |
| 500 | Byte 7 goes 01 to 05 with either brake (brake lights) | Seen on this bike |
| 570 | Byte 1: 08 added while the clutch is pulled in, 40 while either brake is on | Seen on this bike |
| 209, 210 | Change with brake pressure: 209 bytes 3 and 5 and 210 bytes 0-1 with the front brake, 210 bytes 2-5 with the rear | Seen on this bike |
| 555 | High beam lamp: byte 0 goes 42 to 43 and byte 2 03 to 04 while it's lit | Seen on this bike |
| 567 | Left switch cube, two bits per control (01 let go, 10 pressed): byte 0 bits 2-3 joystick pressed in; byte 1 bits 0-1 left, bits 2-3 right, bits 6-7 home button; byte 2 bits 0-1 up, bits 4-5 high beam switch, bits 6-7 down; byte 3 bits 4-5 mode button | Seen on this bike |
| Not seen yet | Horn and cruise control showed nothing. The fog light button press itself wasn't caught, only the on state in 501 on the plug's messages | Unknown |

Bus details: 500 kbit/s, 11-bit IDs for the bike's own messages. The engine computer answers diagnostic questions on 29-bit IDs from address D6 (replies on 18DAF1D6), pins 6 (CAN high) and 14 (CAN low) of the diagnostic plug.

## Try something today with Car Scanner

1. Install **Car Scanner ELM OBD2** (free) from the App Store.
2. Plug the Vgate in, ignition on.
3. In Car Scanner, open **Settings > Adapter** and choose the Bluetooth 4.0 / BLE connection, then pick **IOS-Vlink**. Use the generic OBD-II car profile.
4. Tap **Connect**, then open **Dashboard** or **All sensors**. You'll see whatever standard values the Tiger answers, such as RPM, coolant and throttle.

Car Scanner only shows standard engine values. The Tiger's own messages (gear, switches, ABS) need this page.

## Later: WiCAN

The page keeps the scanner connection separate from everything else, so a WiCAN (MeatPi, about $42) can be added as a second connection later. A WiCAN sees the whole bus at once instead of a few IDs at a time and has a listen-only mode built in.

## Files

- `index.html`: the whole tool in one file. No internet needed after it loads, and nothing leaves your phone.


## Dash tab
The Dash tab shows the Tiger dash (dash.html) in a frame. It takes every bus message from this page's scanner (no second Bluetooth link), plus battery, coolant and intake air. Connecting on the Dash tab starts it by itself. Full screen fills the phone; the × closes it. Tap the dash for its settings (pretend ride or live, day/night, units, split for navigation). It also shows the damping setting (500 byte 1) and a Stand lamp (540 byte 0, bit 3). The guided tests moved to the Diag tab.
