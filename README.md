# Pinewood Derby

A single-page race manager for a Cub Scout pinewood derby. Live at https://jroltgen.github.io/pinewood-derby/

- **Phone check-in:** families scan a QR code (on the Check-in page and the Big Screen). On their phone they snap a photo, name the car, pick a den and a car color, and get a car number back. They can edit it later from the same phone.
- **Table check-in:** check cars in on the race computer with its camera.
- **Car colors:** each car's color shows on its cards on the race screen and the Big Screen.
- **Fair heats:** every car runs once in every lane. Runs are spread out so nobody races back-to-back, and each car meets as many different opponents as possible. The number of lanes is configurable.
- **Outlaw division:** cars in the Outlaw den race in their own heats, with separate standings and finals (or no finals, if you choose).
- **Race control:** tap cars in finishing order (or enter times from a timer).
- **Big Screen:** shows who's racing now, who's on deck and who's in the hole, plus a leaderboard, results after each heat, and a podium for each division at the end. The light, high-contrast theme is for bright rooms; a dark theme is available too.
- **Finals:** the top N cars race again, once per lane, with scores starting fresh.
- **Late arrivals:** a car checked in after the schedule is built gets its own heats. Other cars fill the empty lanes as exhibition runs that don't count.

## How the data flows

Race data is stored in the browser (IndexedDB) on the race computer. Run the Big Screen as a second window on that same computer.

Phones connect directly to the race computer over WebRTC. The public PeerJS server only helps them find each other; car names and photos travel directly between the devices. The race computer must have the app open while phones check in.

Third-party libraries are vendored in `lib/` (see `lib/LICENSES.md`).
