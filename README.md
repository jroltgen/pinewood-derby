# Pinewood Derby

A single-page race manager for a Cub Scout pinewood derby. Live at https://jroltgen.github.io/pinewood-derby/

- **Check-in:** kids snap a photo of their car and give it a name.
- **Fair heats:** every car runs once in every lane. Runs are spread out so nobody races back-to-back, and each car meets as many different opponents as possible. The number of lanes is configurable.
- **Race control:** tap cars in finishing order (or enter times from a timer).
- **Big Screen:** shows who's racing now, who's on deck and who's in the hole, plus a leaderboard, results after each heat, and a podium at the end.
- **Finals:** the top N cars from the prelims race again, once per lane, with scores starting fresh.
- **Late arrivals:** a car checked in after the schedule is built gets its own heats. Other cars fill the empty lanes as exhibition runs that don't count.

Everything is stored in the browser (IndexedDB) on one computer. Run the Big Screen in a second window on that same computer. Use Setup → Download backup during the race.
