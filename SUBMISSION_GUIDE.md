# Khet Ka Saathi — Hackathon Submission Guide

## 30-second introduction

Khet Ka Saathi is a voice-first farm companion designed around a simple idea: farmers should be able to maintain useful farm records by speaking naturally, instead of learning complicated forms or typing every detail. It brings a farm diary, expense tracking, crop-damage documentation, reminders, weather lookup and offline-friendly records into one simple interface.

## Three-minute demo flow

### 0:00–0:25 — The problem
Many farmers do not maintain complete farm records because writing every activity and expense takes time, forms feel complicated, and digital tools may not work reliably in low-connectivity areas.

### 0:25–0:55 — Voice-first farm diary
1. Open the app and choose a speech language.
2. Tap **बोलकर बताएं** once.
3. Say a natural sentence such as: “आज गेहूं के खेत में पानी लगाया और खाद पर 500 रुपये खर्च हुए।”
4. Pause. The browser ends the one-shot recording and the app saves the recognized note automatically.
5. Show the saved records and expense amount.

If speech recognition is unavailable in the demo browser, use the text input as the fallback. Do not claim the app can listen without the farmer tapping the microphone.

### 0:55–1:20 — Farm profile and crop notes
Show the conversational farm profile. Speak or type a crop and field area. Show the extracted crop/area and the editable fields. Explain that symptom notes are reminders to seek local agricultural advice, not automated disease diagnoses.

### 1:20–1:45 — Expense report
Show the monthly expense summary and daily totals. Download the monthly CSV and open it to demonstrate that records can be used outside the app.

### 1:45–2:10 — Crop damage documentation
Enter a short crop-damage description and optionally attach a small photo. Save it and show the entry in history.

### 2:10–2:30 — Reminders and weather
Add a future farm task reminder. Show the weather lookup, explaining that location is requested only after the user taps the weather button.

### 2:30–2:50 — Offline and backup
Explain that records are stored locally in the browser using IndexedDB, with a localStorage fallback. Show JSON backup download and restore. If time permits, load the already-open app once, switch the device to airplane mode, and demonstrate that the app shell and local records remain available.

### 2:50–3:00 — Close
“Khet Ka Saathi helps farmers speak once and keep a useful record of their farming journey. Our next step is secure, consent-based cloud synchronization so a farmer can safely access records across devices.”

## Before presenting

- Use a current version of Chrome on a laptop or Android phone for the most reliable speech-recognition demo.
- Grant microphone permission before the presentation.
- Test the demo sentence and verify the recognized words and amount.
- Keep one sample JSON backup and one CSV report ready.
- Test weather while connected to the internet and allow location only when prompted.
- Do not rely on browser notifications appearing in the background; keep the app open for the reminder demonstration.
- For offline demonstration, open the site once while online before disconnecting.
- Use sample records only; do not enter real personal or sensitive farmer information.

## Honest technical status

- Local offline-friendly storage: implemented with IndexedDB and a localStorage fallback.
- App-shell caching: implemented with a service worker; first visit requires internet.
- Voice entry: browser speech recognition, started by an explicit tap; support depends on browser/device and usually needs internet.
- Expense classification: keyword/rule-based best effort, not a trained AI model.
- Monthly report: totals, daily breakdown and CSV export.
- Reminders: local browser reminders; background delivery is not guaranteed.
- Weather: on-demand Open-Meteo data using browser geolocation; it is an estimate, not a farm-station reading.
- Backup: manual JSON export/import.
- Cloud sync: not enabled. Firebase setup files and security rules are included as preparation, but the app does not yet authenticate users or synchronize records to Firestore/Storage.

## Production roadmap

1. Integrate Firebase Authentication, Firestore and Storage with explicit consent and per-user security rules.
2. Add conflict-safe synchronization and queued offline writes.
3. Expand full interface translations and validate speech recognition for each target language.
4. Add farmer review/correction for extracted categories and amounts.
5. Pilot with farmers and local agricultural experts before offering crop-specific recommendations.
