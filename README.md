# Block Screening

An event app for a private movie screening (a "block screening"), built as **one Google Apps Script web app**. Guests register, get approved, receive an e-ticket with a QR code, and are checked in at the door. There is also a mini-game and a turtle-race prize draw for the night itself.

One deployment serves four pages. You choose the page by adding a word to the end of the link:

| Link ends in | Page | Who uses it |
|---|---|---|
| `?page=form` | Registration form | Guests |
| `?page=scanner` | Door scanner | Door staff, on their phones |
| `?page=admin` | Admin console | Organisers, on a laptop |
| `?page=game` | Doom's Adventure | Guests, on their phones |

All four pages read and write the same Google Sheet, so a registration on the form shows up at once on the admin page and at the door.

---

## Features

### Registration form (`?page=form`)
- A 20-second opening with music, partner logos and the film's logo.
- A live countdown to the registration deadline (months, days, hours, minutes, seconds).
- **Register Now** and **Trailer** buttons. Trailer opens the film's trailer from YouTube in a pop-up.
- The form asks for full name, email, contact number, company, designation and department, plus a photo of the company ID. The ID photo is saved to a Google Drive folder.
- One reservation per email address, and an optional seat limit.
- After sending, the guest sees "waiting for approval". Once approved, their e-ticket appears on the same page and they can save it.

### E-ticket
- A 720 × 1920 picture drawn in the browser: a background picture, the film logo, the guest's name and company, a QR code and partner logos.
- Each guest gets one of several background pictures, and the ticket's glow colour comes from that picture.
- The same picture is shown on the guest's phone, emailed to them when they're approved, and shown on the admin page.

### Door scanner (`?page=scanner`)
- Sign-in for door staff (one device per login).
- Scans the QR code with the phone's camera and shows the result clearly: let in, already checked in, pending, or declined.
- An optional switch checks guests in automatically when scanned.

### Admin console (`?page=admin`)
- Sign-in for organisers (one device per login).
- Live check-ins: a window for each door phone, a list of recent scans, and a search box to look a guest up.
- Guest list with counts (registered, approved, pending, declined, checked in, and per company), search, filters and sorting.
- Approve or decline guests. Approving emails the e-ticket, and declining sends a polite notice.
- Edit or add guests, resend a ticket email, **View ID** (the company ID photo) and **View Ticket** (the e-ticket, big).
- A gallery of every guest's e-ticket, and a CSV download.
- **Turtle race:** a prize draw shown on a big screen. Guests race as turtles dressed as Marvel heroes, with music and confetti for the winner.
- **Doom's Adventure board:** the game's QR code for guests to scan, and the live scores.

### Doom's Adventure (`?page=game`)
- A hop-across-the-road arcade game in 3D (three.js). It switches to a flat 2D view if 3D can't load.
- Guests play with their reservation number. They get three ranked lives, and their best score counts.
- Hero power-ups, gold coins, Marvel trivia scrolls, new areas every kilometre, and a space-shooter stage at 3 km.

---

## How it works

```
Guests' phones ──► ?page=form ─┐
Door phones   ──► ?page=scanner├──► Apps Script (Code.gs, Form.gs) ──► Google Sheet  (guests, scans, scores)
Laptop        ──► ?page=admin ─┤                                   ──► Google Drive  (company ID photos)
Guests' phones ──► ?page=game ─┘                                   ──► Gmail         (e-tickets, notices)
```

- **Apps Script** serves the pages (HtmlService) and does the saving, sign-in and emailing.
- **Google Sheets** is the database. Columns are found by their heading, so the column order can change.
- **Google Drive** keeps the company ID photos.
- **Gmail** sends the e-tickets. They can come from another address you own if it's added under *Send mail as*.
- E-tickets are drawn in the browser (canvas), so the phone, the email and the admin page all show the same picture.

---

## Files

The files are kept as `.txt` so they're easy to copy and paste. In Apps Script, each file's name is the part before `.gs.txt` or `.html.txt` (capital letters count).

| Folder | Files |
|---|---|
| `1 appsscript.json (replace)` | `appsscript.json`: the project's settings (time zone, permissions, web app access) |
| `2 Script files - 5 (use + Script)` | `Code` (settings, pages, sign-in, admin actions), `Form` (saving registrations), `Links` (the four links), `Setup` (first-time setup and a test ticket), `QRCode` (QR code maker, MIT licence) |
| `3 HTML files - 25 (use + HTML)` | Pages: `Index` (form), `Verify` (scanner), `Checkin` (admin), `Game`, `GameBoard`, `Tickets`, `Ticket` (the e-ticket drawing) |
| | Emails: `Email` (approval), `Decline` (not approved) |
| | Turtle race: `Race`, `Race3D`, `RaceHeroes`, `RaceRunner`, `RaceCheer`, `RaceSound`, `RaceSuite` |
| | Pictures and sound: `Background`, `DoomArt`, `FilmLogo`, `Logo`, `Music`, `Sponsors`, `TicketArt`, `TicketBackgrounds`, `Voices` |

---

## Setup

1. **Make the storage.** Create a Google Sheet for the guests and a Google Drive folder for the ID photos.
2. **Make the project.** Go to [script.google.com](https://script.google.com) and create a new project. In *Project Settings*, tick *Show "appsscript.json" manifest file in editor*.
3. **Add the files.** Replace everything in `appsscript.json`. Add the 5 script files with **+ > Script** and the 25 HTML files with **+ > HTML**, using the same names. Paste each file's contents in.
4. **Fill in the settings** at the top of `Code.gs` (see below): your Sheet link, Drive folder link, event details, closing date, and the sign-in names and passwords.
5. **Run `setUp`** once from the editor and click *Allow*. It makes the tabs and checks the setup.
6. **Deploy.** Go to *Deploy > New deployment > Web app*, with *Execute as: Me* and *Who has access: Anyone*. Copy the `/exec` link.
7. **Save the link.** Paste the link into `MY_LINK` in `Links.gs`, save, and publish a new version (see below). Running `saveLinks` shows your four links in the Execution log. The QR code on every ticket opens this link's scanner page.
8. *(Optional)* To send tickets from another address, add it in Gmail under *Settings > Accounts and Import > Send mail as* and put it in `EMAIL_FROM`.
9. Run `sendTestTicket` to email yourself a sample ticket.

### Publishing a change without changing the link
Save, then go to **Deploy > Manage deployments >** your deployment **> pencil (Edit) > Version: New version > Deploy**.
Don't use *New deployment* again: it creates a new link, and QR codes that are already printed or emailed won't open it.

---

## Settings (`CONFIG` in `Code.gs`)

| Setting | What it does |
|---|---|
| `SPREADSHEET_LINK`, `ID_FOLDER_LINK` | Your Google Sheet and Drive folder |
| `ADMINS`, `STAFF` | Sign-in names and passwords: admins for `?page=admin`, staff for `?page=scanner` |
| `ALLOW_EASY_PASSWORDS` | `false` refuses passwords shorter than 8 letters |
| `DESKS`, `GUEST_LIST_ONLY` | Which door phones each laptop shows, and which admins see only the guest list |
| `ONE_DEVICE_PER_LOGIN` | Signing in on a new device signs the old one out |
| `RESERVATION_CLOSES_AT` | When registration closes (also what the countdown counts down to) |
| `BLOCK_DUPLICATE_EMAILS`, `MAX_SEATS` | One reservation per email, and an optional seat limit |
| `EVENT` | Film name, date, time and venue |
| `REQUIRE_APPROVAL` | New registrations wait for an admin's approval |
| `EMAIL_FROM`, `EMAIL_FROM_NAME` | The sender of the e-ticket emails |
| `TICKET_BACKGROUND` | `'guest'` (each guest always gets the same picture) or `'random'` |
| `GAME_TAB`, `GAME_TEST_CODE` | Where game scores go, and a code for unranked test games |

`VERSION` (just below `CONFIG`) is shown on the sign-in pages, so you can see which version a link is running.

---

## Security notes

- **Never commit real passwords, Sheet or Drive links, or email addresses.** Put placeholders in `Code.gs` before pushing to a public repository.
- The web app runs as the owner's account and is open to anyone with the link. The admin and scanner pages are protected only by their sign-in, so use long passwords and keep `ALLOW_EASY_PASSWORDS` set to `false` for a real event.
- Functions meant for the editor (`setUp`, `sendTestTicket`, `saveLinks`) only run for the project's owner.

---

## Credits and disclaimer

This is a fan-made event tool and is not affiliated with or endorsed by Marvel, Disney or any studio. *Avengers: Doomsday*, its logo, characters, artwork, music and trailer belong to their owners and are used here for a private screening only. The partner logos are made-up placeholders.

The QR code maker is [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase (MIT licence). 3D graphics use [three.js](https://threejs.org) (MIT licence).
