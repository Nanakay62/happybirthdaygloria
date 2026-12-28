# Gloria's Journal & Birthday Keepsake

A private, year-round cream cotton-paper journal and birthday keepsake hosted on GitHub Pages. No accounts, servers, or databases are required. Everything Gloria writes and saves stays strictly inside her browser via `IndexedDB` (with `localStorage` fallback), and the site works offline as an installable phone app.

## How It Works

- **Year-round Journal mode (default):** Opens to a calm cotton-paper desk with Today writing, mood weather, daily slips, voice dictation, ambient soundscapes (`Quiet`, `Rain`, `Fireplace`), `Pages` monthly archive, `Calendar`, `Letters`, and `Keepsakes`.
- **Automatic Birthday awakening:** Every December 14 (or anytime she taps **Birthday** in the top bar), the candle, photo prints, and birthday letter return.
- **In-app Guide for Gloria:** Tap **Guide** in the top navigation bar or footer (or **Read guide** on the welcome slip) for a five-part booklet explaining every corner of her space without spoiling hidden surprises.

## File Map

| File | Purpose |
| --- | --- |
| `index.html` | Live GitHub Pages entry point (keep identical to `birthday.html`) |
| `birthday.html` | Main app markup, styling, and interactive script |
| `keepsakes.js` | All year-round notes, pinned messages, countdowns, monthly chapters, vouchers, invisible ink, jar slips, riddles, and scrapbook prints |
| `letters.js` | Rotating **Open When...** letter decks and the sealed `BIRTHDAY_TIME_CAPSULE` |
| `photo1.jpg`, `photo2.jpg`, `photo3.jpg` | Birthday portrait prints |
| `manifest.json`, `sw.js`, `icon-*.png`, `apple-touch-icon.png` | Installable phone app metadata and offline service worker cache |

## Maintaining the Site on GitHub (Web or Mobile)

Most updates only require editing `keepsakes.js` or `letters.js` directly on GitHub and committing the change. GitHub Pages updates within a minute or two.

### 1. Pin a note to her Today desk
Open `keepsakes.js` and edit `pinnedNote`:

```js
pinnedNote: {
  date: "2027-01-05",
  text: "Good luck with your shift today. Dinner is on me tonight."
},
```

To hide the pinned note, set `text: ""`. Whenever you change `text`, it reappears on her desk automatically.

### 2. Enable 1-tap WhatsApp voucher claims
In `keepsakes.js`, set `nanaWhatsapp` to your number in international format with no `+` or spaces (for example `"233201234567"`). Leave it blank (`""`) to let her pick your chat inside WhatsApp.

### 3. Add or edit "Open When..." letters
Open `letters.js` and find `window.OPEN_WHEN_ENVELOPES`. Add new quoted lines inside any envelope's `messages` array (remembering a comma after each line except the last), or copy an envelope block with a new unique `id` to add a new envelope. Gloria sees each message once before the deck reshuffles.

### 4. Prepare next year's Birthday Time Capsule
Open `letters.js` and edit `window.BIRTHDAY_TIME_CAPSULE`:

- `label`: Heading shown on the envelope (e.g. `"Open on your next birthday"`)
- `sealedAt`: Date written (`"YYYY-MM-DD"`)
- `unlockDate`: Date the red heart-and-padlock seal opens (`"YYYY-MM-DD"`)
- `sign`: Signature name
- `body`: Full letter text inside quotes

### 5. Add new photos to the Scrapbook
1. Upload the photo (for example `photo4.jpg`) into the root folder of this repository.
2. Open `keepsakes.js` and add an entry to `scrapbookPrints`:

```js
scrapbookPrints: [
  {
    photo: "photo4.jpg",
    pos: "50% 25%",
    date: "2027-01-18",
    caption: "Weekend walk",
    backNote: "Good food and long laughs."
  }
]
```

### 6. Update Countdowns, Vouchers, Monthly Chapters & More
All of these live in `keepsakes.js`:

- **`countdowns`**: Add or update `{ id, label, date }` objects (`"YYYY-MM-DD"`).
- **`specialDates`**: Add `"MM-DD"` entries for anniversaries or holidays.
- **`timeWindowNotes`**: Short notes shown during late-night or early-morning hours.
- **`dailySlips`**: Rotating margin slips shown on the `Today` desk.
- **`fullMoonLetters`**: Letters unlocked only on real full-moon nights.
- **`invisibleInkLetters`**: Short notes revealed by pressing and holding to warm the paper.
- **`monthlyChapters`**: Twelve monthly letters (`month: 1` through `12`) that unlock on the 1st of each month.
- **`scratchVouchers`**: Gold-foil date/favor cards. Give any replacement voucher a fresh unique `id` so it arrives un-scratched.
- **`littleThingsJar`**: Folded idea slips Gloria can draw anytime.
- **`riddleBox`**: Personal clues with lowercase accepted `answers` arrays and a hidden `secret` note.

### 7. Add a new yearly Birthday edition
Each birthday has its own page. In `letters.js`, find `window.BIRTHDAY_EDITIONS` and add an entry for the new year (a commented template sits above it). Upload the new photos first, then fill in `year`, `unlockDate`, `title`, `sign`, `letter`, and three `memories`. The edition stays hidden until its `unlockDate`, so you can write it months ahead. Older years are kept under **Past birthdays** at the end of the birthday letter. The 2026 edition uses the content built into `birthday.html`.

Wishes: after blowing out the candle, Gloria can write a wish. It is stored privately on her device (`gloria_birthday_wishes_v1`, included in her backup), sealed until the next December 14, and shown back to her on the next birthday screen with the buttons "It came true" and "Not yet". Sealed wishes are also listed in her Letters tab.

### 8. Editing `birthday.html` / `index.html` and offline cache
If you change layout, styles, or JavaScript in `birthday.html`:

1. Keep `index.html` an exact copy of `birthday.html` so GitHub Pages serves the updated file at the root URL.
2. Bump `CACHE_NAME` in `sw.js` (for example from `"gloria-keepsake-v4"` to `"gloria-keepsake-v5"`) so installed phone apps refresh cleanly.

## Editorial Style Guide

To keep the journal feeling like printed cotton stationery rather than a generic app template:

- Write in warm, plain sentences.
- Avoid em dashes (use commas, periods, or colons instead).
- Avoid emojis and decorative sparkle symbols.
- Keep `Lanterns` and `Still` as the only background atmosphere options.
- Preserve Gloria's existing photo captions and backup/privacy storage keys.

## Local Preview & Verification

From this folder, run a quick local static server (for example `python -m http.server 8835`) and open `http://localhost:8835/index.html` in a browser. Service worker registration works on `localhost` and HTTPS.
