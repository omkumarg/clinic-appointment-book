# CareSetu

CareSetu is a free, Hindi-first appointment booking and token queue for small clinics in Bihar, India. Most small clinics there run on walk-ins and a paper register: patients arrive early and wait in a crowd because there is no way to hold a time. CareSetu puts a QR code on the counter. The patient scans it, sees the doctor's free slots, books with a name and phone number, gets a confirmation mail with a token number, and can check on their own phone how many patients are ahead. The clinic sees the whole day's queue on one screen, and every booking lands in the clinic's own Google Calendar.

The site is live at https://caresetu-bij.pages.dev/

## How it works

1. The patient scans the QR card kept at the counter. It opens the booking page for that doctor, with free slots read from the doctor's Google Calendar.
2. The patient picks a slot and enters a name, phone number and, optionally, an email. The booking is written to the calendar, a confirmation mail goes to the patient and the clinic, and the patient gets a status link.
3. The status link shows the patient's token and how many patients are ahead. The page re-checks itself every 20 seconds, so a change can take up to 20 seconds to appear.
4. Staff open the staff QR (the same link with `panel=1`) and enter the staff PIN. From the panel they call the next patient, mark no-shows, pause the queue, mark the doctor 10, 20 or 30 minutes late, block time for lunch or leave, and cancel or move an appointment.

## Features

- Booking by QR scan. No app to install and no patient account.
- Free slots come from the doctor's real Google Calendar, so blocked time is never offered.
- One patient per slot: a second request for the same slot is rejected.
- Confirmation mail to the patient and the clinic, mail on cancel and reschedule, and an optional reminder mail before the appointment.
- Token queue in appointment order, with the patient's position on their own phone.
- Staff panel behind a PIN that is checked on the bridge, not in the browser. Only a hash of the PIN is stored, and repeated wrong attempts lock it.
- Several doctors in one clinic, each with their own calendar, hours, slot length, link and QR.
- Printable tent card and card sheet, with separate patient and staff cards, generated in the browser.
- Hindi UI throughout.
- Demo mode: without a connected Google account the app runs entirely on the phone and keeps bookings in browser storage.

## What is in this repository

- `site/` - the public site.
  - `index.html` - landing page and the clinic link/QR generator. All client-side; the QR encoder is written in plain JavaScript.
  - `doctor.html` - the page for clinics and doctors.
  - `print.html` - printable counter cards.
  - `c/` - per-clinic pages. `c/index.html` lists them, and each clinic has its own page and QR card under `c/<clinic>/` and `c/<clinic>/qr/`.
- `v2/` - the app and its backend.
  - `index.html` - booking page, patient status page, staff panel and the one-time setup screen.
  - `clinic-bridge.gs.txt` - the Google Apps Script bridge: Calendar, Gmail and queue state.
  - `google-setup.txt` - step-by-step setup guide, in Hindi.
- `index.html` - an earlier single-file version of the clinic appointment list, kept for reference. The current app is in `v2/`.

The contents of `site/` are what gets uploaded to Cloudflare Pages, so `site/index.html` is the site root and `site/c/...` is served at `/c/...`.

The Apps Script files are `.txt` because they are copied and pasted into the Apps Script editor.

## Tech stack

- Front end: plain HTML, CSS and JavaScript in single files. No framework, no bundler, no build step, no package manager. Fonts and images are inlined, so pages make no third-party requests. No analytics.
- Backend: a Google Apps Script web app, deployed on the clinic's own Google account. It reads and writes Google Calendar, sends mail with Gmail, keeps clinic, doctor and queue state in Script Properties, and checks the staff PIN on the server side.
- Hosting: static files on Cloudflare Pages. There is no server or database of ours; bookings go straight into the clinic's Google account.

## Status

In active development, early. The app has been run against a real Google account in testing, covering booking to calendar event, confirmation mail, cancel, reschedule and the queue, but it is not yet running in a live clinic and no clinic depends on it.

Known limitations, stated plainly:

- Booking and staff links carry the clinic and doctor name in the URL, so anyone holding a link can read the name.
- The PIN on the phone is a casual lock that hides the panel; the real check is on the bridge.
- The bridge is deployed by hand for each clinic, following `v2/google-setup.txt`.

## Running it locally

Both folders are static, so nothing needs to be installed. From the repository root:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/site/` for the public site or `http://localhost:8000/v2/` for the app. Opening the HTML files directly from disk also works.

The app starts in demo mode, where bookings stay in the browser's local storage and no calendar or mail is touched. To connect a real Google account, deploy the bridge as described in `v2/google-setup.txt` and paste the web app URL into the setup screen in `v2/index.html`.
