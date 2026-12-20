# Pinewood Derby

A single-page race manager for a Cub Scout pinewood derby. Live at https://jroltgen.github.io/pinewood-derby/

- **Phone check-in:** families scan a QR code (on the Check-in page and the Big Screen). On their phone they snap a photo, name the car, pick a den and a car color, and get a car number back. They can edit it later from the same phone.
- **Table check-in:** check cars in on the race computer with its camera.
- **Car colors:** each car's color shows on its cards on the race screen and the Big Screen.
- **Fair heats:** every car runs once in every lane. Runs are spread out so nobody races back-to-back, and each car meets as many different opponents as possible. The number of lanes is configurable.
- **Outlaw division:** Outlaw cars race in the same heats as everyone else, but have their own standings and don't qualify for the finals. With finish-place scoring, Scouts are ranked by the share of other Scouts they beat, so an Outlaw never costs a Scout.
- **Race control:** tap cars in finishing order (or enter times from a timer).
- **Big Screen:** shows who's racing now, who's on deck and who's in the hole, plus a leaderboard, results after each heat, and a podium for each division at the end. The light, high-contrast theme is for bright rooms; a dark theme is available too.
- **Finals:** the top N cars race again, once per lane, with scores starting fresh.
- **Late arrivals:** a car checked in after the schedule is built gets its own heats. Other cars fill the empty lanes as exhibition runs that don't count.

## How the data flows

Race data is stored in the browser (IndexedDB) on the race computer. Run the Big Screen as a second window on that same computer.

Phone check-ins go through a Firebase Realtime Database that works like a mailbox. A phone drops off a check-in, the race computer saves it locally and replies with a car number, and the online copy of the name and photo is deleted. The race computer can be off when families check in; it collects waiting check-ins when the app is next open.

Setup: put the project's web config in `firebase-config.js`, turn on Anonymous sign-in, and publish `database.rules.json` as the Realtime Database rules.

Third-party libraries are vendored in `lib/` (see `lib/LICENSES.md`).
