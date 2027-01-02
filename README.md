# Collar

A dark, mobile-first weightlifting tracker built for a 3-on / 1-off split. It covers planning lifts, logging every set during a workout, and charting progress over time.

The live app runs as a Claude artifact. It keeps your exercises, program days and workout history in that artifact's own private database, which Claude can also read and edit from chat.

## What's new in 2.0

- **Drop sets on any set.** Tap a set's number in the workout to add a drop set right under that set, even on a one-set exercise. Each drop starts 20% lighter than the set above it (change the cut in Settings), you can stack several, and logging one leaves the rest timer running. Removing a set removes its drop sets with it.
- **"Time to move up?" nudge.** When an exercise comes up and last time at least one working set reached 10 reps (change the number in Settings, 0 turns it off) at the weight you're about to start with, the app offers +5 or +10 lb (+2.5 or +5 kg). Pick one and set 1 starts there, with the sets after it following. It asks once per exercise per workout, and you can turn it off for a single exercise.
- **Bodyweight exercises read BW.** New exercises named like a bodyweight move (pull-ups, chin-ups, dips, push-ups, leg raises and similar) get Bodyweight picked automatically, and their weight box shows BW instead of a barbell weight. Type +25 for added weight.
- **Progress = the last 5 days.** The Progress tab opens on total load (weight × reps, drop sets included) and volume (sets and reps) for the last 5 days, compared with the 5 days before, with a bar per day, each workout, which exercises carried the load, and a 60-day trend in 5-day blocks. A dropdown below picks any exercise for its own chart.
- **This week, day by day.** Progress and Train show the current week Sunday to Saturday with each weekday and date: days you trained in that workout's colour (tap to open it), today outlined, and the rotation's planned days ahead dashed. A bar tracks your weekly goal, which is set in Settings. This replaces the 16-week grid.
- **New look.** Frosted-glass surfaces over a softly lit dark background, the iPhone's own system typeface in light and regular weights instead of a bold condensed face, hairline borders, and a glass tab bar docked to the bottom edge. No web fonts, so it also opens faster.
- **Beta tab** for testers to send bug reports and suggestions, plus a first-run walkthrough.
- **2.2: startup splash and a full beta-test round.** The app opens on the Collar icon (iOS launch images for every current iPhone size, then a short in-app splash). Fixes from 8 test passes:
  - Weights: a minus sign, letters or "1e3" are refused instead of misread; "22,5" reads as 22.5; every weight box takes BW, +25, commas and "lb".
  - Logged sets can't be edited down to 0 reps or an empty weight, and a quick double tap on ✓ no longer un-logs the set.
  - Exercise editor: reps typed high-to-low are flipped, a blank end of the range copies the other end, blank step and rest keep sensible defaults, and duplicate exercise names are refused (also when renaming).
  - Days: a nameless day says why it won't save.
  - Finishing and editing workouts: no future dates, minutes capped at 600, calories at 5,000; editing away every set asks you to use Delete instead.
  - Settings boxes stay within sensible limits and show the value actually saved; clearing a box keeps the old value.
  - Restore cleans up odd or hand-edited backups instead of breaking screens.
  - If the phone's storage is full, the header and a notice say so instead of losing changes quietly.
- **2.7: calendar title fits on every screen size.** The month and year start at a steady size and step down only when they need to, so even "September 2027" next to the Today button stays on one line on the smallest iPhones.
- **2.6: smaller month title.** The month and year on the Calendar tab always fit on one line.
- **2.5: weeks start on Sunday.** The Calendar tab, the This week card and the weekly goal now run Sunday to Saturday, like a wall calendar.
- **2.4: Train opens on today's workout.** The Train screen now leads with "Today's workout" over the day's name ("Today" on a rest day, "Next workout" once you've saved a workout today). When you last did that day moved to the exercise count line.
- **2.3: design review fixes.**
  - Walkthrough cut from 22 tips to 12, each one placed right beside what it points at; Skip tour ends all of them, and time spent reading the workout tips no longer counts toward the workout clock.
  - Starter splits list every exercise before you commit, include their rest days in the rotation, and set the weekly goal to match (3 for Push · Pull · Legs and Full body, 4 for Upper · Lower).
  - The next set's ✓ is an outline until you type reps, then fills, so it's clear when a set is ready to log; the drop-set label under each set number is easier to see.
  - The rest timer always shows the exercise's own rest length as a chip.
  - Finish summary counts working sets and drop sets separately, shows the volume's unit, and warns when exercises weren't started.
  - Progress labels the 1RM figure as an estimate with its unit and hides the load trend until there are two blocks to compare; the calendar spells out weekdays; the header says "Saved on this phone".
- **New name: Collar,** with a spring-clip collar icon. Backups made before the rename still restore.
- **Swipe to delete.** Swipe a set left in the workout to delete it, or an exercise to take it out of the workout, a training day, or the library. Every delete asks first and can be undone from the notice that follows. Deleting a set only changes today's workout, not the program.
- **Press and hold to rename.** Hold an exercise's name in the workout or in Program to rename it.

## What's in this repository

| File | What it is |
|---|---|
| `index.html` | The whole app in one file: layout, styles and code. There's no build step. |
| `manifest.webmanifest`, `icons/` | Home Screen app setup: name, full-screen mode and the bumper-plate icon. |
| `data/program.json` | A reference snapshot of the original program: every exercise (sets, rep range, step, rest, notes) and the five days in order. Workout history isn't included, and the app doesn't load it. |

## Features

- **Train:** pick the day (or follow the rotation) and switch individual exercises on or off for that day. Start the workout.
- **Set table:** each set gets its own weight and reps, which you type in and confirm with a check. Grey hints show your previous set or your last session. Each exercise has two working sets plus an optional third, and you can add more. Weights fill in for you, and changing set 1 carries down to the sets below it. Bodyweight moves show **BW** (type `+25` for added weight).
- **Drop sets:** tap a set’s number to add a lighter row right under that set (20% lighter by default, set in Settings). Drop sets don't count toward progression and don't touch the rest timer.
- **Rest timer:** it starts automatically after each set, using that exercise's rest time. It has −15 s / +15 s / Skip, preset buttons (editable in Settings), and an option to save a preset as the exercise's default.
- **Notes per exercise:** written during the workout and carried into the next workout for that exercise.
- **Progressive overload:** each exercise keeps a suggested weight. It goes up by the exercise's step once every working set reaches the top of the rep range, and drops after repeated misses (configurable). The finish screen asks you to confirm any change.
- **Calendar:** each day shows what's done, planned or next in the rotation. You can plan future days, log a past day, and edit any session's date, length, sets, calories and notes.
- **Progress:** estimated 1RM, top set and volume per lift, weekly volume, a consistency grid, calories per session, and personal bests.
- **Program editor:** add, rename, reorder and delete days and exercises. Every field is editable. Swipe an exercise left to remove it; press and hold its name to rename it.

## Home Screen app

If this folder is hosted as a website (for example on GitHub Pages), open it in Safari on iPhone and choose **Share → Add to Home Screen**. It installs as **Collar** with the spring-clip collar icon and opens full screen, without Safari's address bar.

## Running it outside Claude

Open `index.html` in any browser, or host it on GitHub Pages. Outside Claude, the private database isn't available, so the app saves to that browser only. A new install starts empty, with starter templates or a blank program, so the link can be shared: each person's data stays on their own phone. `data/program.json` is a reference snapshot of the original program and isn't loaded automatically. The header shows **This device only** when that's the case. To move data between the two, use **Settings → Copy backup** and **Restore from backup**.

## Limits

- **Apple Health:** a web page can't read it. Apple only gives that access to native iPhone apps. Type the calories from your Apple Watch workout summary into the Finish screen instead.
- **Estimated 1RM:** uses the Epley formula, weight × (1 + reps ÷ 30).
