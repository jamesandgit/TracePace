# TracePace

A sim-racing fuel and pit strategy calculator.

**Live:** https://jamesandgit.github.io/TracePace/

Add it to your phone's home screen from the browser. It installs as an app and, after the first load, works offline.

![TracePace on a phone in the dark theme: Sprint mode, a 25-minute timed race, fuel in litres](docs/screenshot.png)

## What it does

Sprint plans a single stint. Endurance plans stints, pit stops, and the time lost in the pits.

The example race is filled in, and the fuel for the current inputs is shown straight away. Change a number and the fuel updates with it. On a desktop window the tank field stays clear of the pinned fuel bar. The pinned bar hides while the results fuel is on screen, and comes back when that figure scrolls away.

A race is timed (hours and minutes) or a fixed number of laps. On a timed race the lap count rounds up to the lap the leader finishes after the timer, and includes one more lap if the time divides exactly by the lap time. On an endurance timed race, pit time loss shortens the green-flag time and can change that count.

The safety margin is extra laps of fuel. It sits with the race inputs, defaults to 1, and can be 0. It is the only fuel buffer, for a formation lap, a safety car, or an early stop. It does not change the race distance.

Endurance uses tank capacity to set stint length and the minimum number of stops. The results list how much fuel to add at each stop, and the earliest and latest lap each stop can happen. When a stop is planned, the results also show the fuel per lap that would drop one stop, for the same lap count. In Sprint the tank is optional and only warns you when the fuel will not fit. Sprint has no stops. If a tank is entered and the fuel will not fit, the results show the fuel per lap that would finish on that one tank.

Fuel can be entered in litres or gallons. Switching units converts the numbers, and the choice is remembered.

The last race on that device is remembered and restored the next time you open the calculator. You can also save a race as a car, track, and game combo and load it again from the Saved tab. Copy Summary copies the result as text. Copy Link copies a link that opens the same race, including the mode, format, duration or laps, fuel, lap time, safety margin, tank, pit time, units, and car, track, and game when those are set. Opening that link fills the calculator and does not change saved combos. The Manage tab edits those lists. Cars, tracks, and games start from a built-in set.

Light and dark can follow the device, or you can choose light or dark. That choice is remembered on the device.

## Saved data

Saved races, the last race, custom lists, the unit choice, and the theme choice live in the browser's local storage on that device only. They are not synced. iPhone Safari may clear that storage after 7 days without use, unless you open the app from the home screen. The home screen install keeps a separate store, so save the race again from there if you want it kept.

The Saved tab can export and import a JSON backup.

## Run locally

Any static server works. From this folder:

```
python3 -m http.server
```

Then open http://127.0.0.1:8000. There is no build step.

## Project structure

`index.html` (the app), `manifest.json`, `sw.js`, `data/cars-tracks.json`, plus `icons/`, `favicon/`, and `fonts/`.
