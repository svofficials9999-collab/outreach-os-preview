# Outreach OS - SV PRIME REALTY

A follow-up system for real estate leads. It writes the next WhatsApp message for each lead in Telugu (or English), opens WhatsApp with that message already typed, and tracks every lead's stage, last contact and next follow-up date.

Nothing is sent automatically. The app never messages anyone, never bulk-sends, never scrapes or buys numbers. You press send in WhatsApp yourself.

## What it does

- **Today** - every lead whose follow-up is due or late, with the exact next message.
- **Board** - every lead on a stage board: New, First reply, Site visit, After visit, Price talk, Deal won, Lost, Dormant.
- **Message per stage** - first reply, site visit invite, after-visit follow-up, price discussion, dormant re-engagement, thank-you/referral, soft re-engagement after lost. Three wordings per stage; tap the refresh button for another.
- **One tap** - WhatsApp opens with the message typed for you to send. Tap "sent" and the stage and next date move on automatically (with undo).
- **Import** - paste your TEAM LEADS CSV export, a plain list, or a JSON backup. Duplicate numbers are skipped.
- **Backup** - JSON export/import from the Data tab.
- **Telugu / English** toggle, mobile-first, works offline after the first open, installable to the home screen.

## Privacy

All leads live in the phone's own browser storage (`localStorage`). No server, no account, no analytics, no third-party scripts, no external fonts. Clearing browser data deletes the leads, so export a JSON backup from the Data tab now and then.

## Files

- `index.html` - the whole app (HTML, CSS, JS, no build step)
- `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png` - installable/offline shell

Created by D. Srinivas.
