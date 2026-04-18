# Carter - Athlete Tracker

A single-file HTML workout tracker for Carter — track sprints with strength and upper-body training mixed in.

## Features

- **Home dashboard** with today's workout, calories, macros, hydration, and weekly set count
- **Weekly program** with separate gym, home, and family workout tracks — every day has exercises with sets, reps, coaching tips, and auto-calculated target weights based on your PRs
- **Log workouts** by exercise with multi-set support and notes
- **Personal Records** for lifts (squat, bench, deadlift, power clean, pull-ups, etc.) and speed (100m, 200m, 400m, 40yd, 1 mile)
- **Workout history** — last 30 days, grouped by date
- **Hydration tracker** with daily cup goal
- **Nutrition & macros** with a 128-food database, custom food entry, and bodyweight-based macro targets
- **Season goals** that auto-update as you log PRs
- **Everything saves locally** in the browser — no account, no server, works offline once loaded

## How to Use

Just open `carter.html` in a browser (desktop or mobile). Add it to your home screen on iOS or Android for an app-like experience.

1. Enter height and weight on the Home tab
2. Log any PRs you already have on the Records tab
3. Hit GYM, HOME, or PRACTICE on the home screen to jump into today's workout
4. Tap LOG next to any exercise to record your sets

All data stays in your browser's localStorage — nothing leaves your device.

## Tech

Single HTML file. No build step. No dependencies beyond a Google Fonts stylesheet. Works in any modern browser.
