# MemoryLab

A mobile-first digit memorization trainer with a separate daily activity checklist.

## Features
- **Classic digit training:** choose a sequence length and memorization time, then recall the sequence.
- **Built-in numeric keypad:** enter answers without opening the phone keyboard.
- **Accuracy feedback:** compare each recalled position with the correct sequence.
- **Memory streak:** a day counts when you complete and submit a digit-training session.
- **Daily activities:** add your own tasks each day and tick them off.
- **Separate activity streak:** a day counts only when every activity on that day's list is complete. This streak is independent of memory training.
- **Progress history:** see recent sessions and activity days.
- **Installable and offline-ready:** add to the phone home screen; the service worker caches the app shell after its first online visit.

## Run locally
Open `index.html` in a browser. For service-worker, offline, and install support, serve the folder over HTTPS or localhost.

## Publish with GitHub Pages
1. Open the repository's **Settings → Pages**.
2. Choose **Deploy from a branch**.
3. Select `main` and `/(root)`, then save.

## Privacy
Training history, streaks, and daily tasks are stored in this browser's local storage. There are no accounts or external APIs. Clearing browser data will clear this local progress.
