# Pinewood Derby

A single-page race manager for a Cub Scout pinewood derby. Live at https://jroltgen.github.io/pinewood-derby/

- **Phone check-in:** families scan a QR code (on the Check-in page and the Big Screen). On their phone they snap a photo, name the car, pick a den and a car color, and get a car number back. They can edit it later from the same phone.
- **Table check-in:** check cars in on the race computer with its camera.
- **Car colors:** each car's color shows on its cards on the race screen and the Big Screen.
- **Fair heats:** every car runs once in every lane. Runs are spread out so nobody races back-to-back, and each car meets as many different opponents as possible. The number of lanes is configurable.
- **Outlaw division:** Outlaw cars race each other in Outlaw heats spread evenly through the night and clearly marked on every screen. Empty lanes in those heats get Scout cars running just for fun, which don't count for anyone. Outlaws have their own standings and don't qualify for the finals.
- **Scoring:** points for place, highest total wins (with 4 lanes: 1st = 4, 2nd = 3, 3rd = 2, 4th = 1), or average times from a timer. With times, a car that doesn't finish (DNF) counts as 0.5 seconds slower than the slowest finisher in that heat.
- **Ties:** broken by head to head (only heats where the tied cars raced each other), then most 1st places, then in the finals the preliminary place, then a run-off for the top 3. When a step separates only some of the cars, the rest start again with just each other. The Standings page shows how each tie was settled, step by step, with the heats that decided it.
- **Race control:** tap cars in finishing order (or enter times from a timer).
- **Big Screen:** shows the check-in wall (15 cars at a time), who's racing now and who's on deck, cards that move to 1st, 2nd, 3rd as places are entered, the live leaderboard, and a podium for each division at the end. Scout heats are blue and Outlaw heats are rust. It's designed for a projector in a bright room; a darker background is available in Setup.
- **Finals:** the top N cars race again, once per lane, with scores starting fresh.
- **Late arrivals:** late cars are mixed into the heats that haven't run yet. Every car still gets exactly one counted run per lane, heats already raced never change, and each late car adds about one heat. Undo is available until the next heat is saved.

## How the data flows

Race data is stored in the browser (IndexedDB) on the race computer. Run the Big Screen as a second window on that same computer.

Phone check-ins go through a Firebase Realtime Database that works like a mailbox. A phone drops off a check-in, the race computer saves it locally and replies with a car number, and the online copy of the name and photo is deleted. The race computer can be off when families check in; it collects waiting check-ins when the app is next open.

Setup: put the project's web config in `firebase-config.js`, turn on Anonymous sign-in, and publish `database.rules.json` as the Realtime Database rules.

Third-party libraries are vendored in `lib/` (see `lib/LICENSES.md`).

## Tests

Open `tests.html` (for example https://jroltgen.github.io/pinewood-derby/tests.html) and click **Run tests**. It plays out thousands of random race nights with the app's real scheduling code, adds late cars at random points, checks the schedule rules after every step, checks the tiebreaker rules, and runs a fairness simulation. It never touches saved race data or Firebase.
