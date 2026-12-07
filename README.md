# NOVA

A neon arcade survival game that runs in your browser. No install needed.

**▶ Play it here:** https://pratham-barde.github.io/nova/

## How to play

| | |
|---|---|
| **Move** | Your glowing orb follows the mouse (on a phone, drag anywhere) |
| **Collect** | Grab yellow sparks fast to build your combo and charge the Nova |
| **Detonate** | When the bar is full, **click** or press **Space** to blow up everything nearby |
| **Pause / Mute** | **P** / **M** |

**On a phone:** drag anywhere on the screen to steer (your finger never covers the orb), and tap the **NOVA** button (or tap with a second finger) to detonate. The pause button is at the top. It works in portrait or landscape and vibrates when you get hit on Android.

Avoid the pink seekers, the orange darts (watch for their aim line) and the green swarms.
You have 3 lives, and the game speeds up the longer you survive. Your best score is saved in your browser.

## World leaderboard
After each game you can submit your score with your name and (optionally) your city. The **🏆 World Leaderboard** shows the top 10 players everywhere, with country flags.
Scores are stored in Firebase Firestore. Anyone can read them and add a valid score, but nobody can edit or delete them.

## Site stats
See how many people visited and played: **https://pratham-barde.github.io/nova/stats.html**
(anonymous counts only: no names, no IP addresses).

## Features
- Warping neon grid, particles, screen shake and slow-motion on big hits
- Sound effects generated in the browser (no audio files)
- One single `index.html` file: HTML, CSS and JavaScript, no frameworks

## Run it yourself
Download `index.html` and open it in any browser.
