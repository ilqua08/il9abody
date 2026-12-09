# il9aBody

A mobile-first workout PWA for the user's bodyweight program. It includes a guided exercise-by-exercise session, form cues, timed run and plank sets, automatic rest intervals, workout history, body-weight and strength tracking, XP, levels, and achievements. Nutrition tracking has been removed from the app interface.

## Weekly program

- Monday: Rest
- Tuesday: Push-ups, decline push-ups, and diamond push-ups — 4 × 10 each
- Wednesday: Rest
- Thursday: Easy 20-minute run, plank 3 × 30 seconds, lying leg raises 3 × 10, pull-ups 5 × 10, dips 5 sets to maximum clean reps
- Friday: Rest
- Saturday: Squats — 5 × 20
- Sunday: Pull-ups 5 × 5, push-ups 4 × 10, chin-ups 5 × 5

Guided sessions advance one set at a time. Completing a rep set starts a two-minute rest timer; pull-ups and dips use 2½ minutes. The run and plank use their own countdowns, then move into the rest timer. Dips let the user record the clean reps achieved in each set.

## Preview locally

Serve this folder over localhost and open it in a browser. Service worker and iPhone installation features require HTTPS (or localhost); opening the HTML file directly does not enable PWA features.

## Install on iPhone

1. Open [il9aBody](https://il9abody.ilquaabdellah.workers.dev/) in Safari.
2. Tap **Share → Add to Home Screen → Add**.
3. Launch il9aBody from its Home Screen icon.

The app stores progress on the current device and does not synchronize data between devices. Export a backup before clearing browser data or changing devices.

## Reminders and deployment

Workout reminders are checked while the app is open. iOS does not deliver reliable background reminders for this static PWA. The hosted app is published from the `main` branch at the Cloudflare Workers URL above; the folder can also be deployed to another HTTPS static host without a build step.
