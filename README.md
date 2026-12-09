# Happy Birthday My Love 💗

A virtual birthday cake-cutting surprise: blow out the candles (tap or real mic blow), cut the cake, our photos, reasons I love you, a typed love letter, and one last question.

Edit her name, photo captions, reasons and the letter at the top of the `<script>` in `index.html`.

Deploy on Render: New → Static Site → this repo → Publish directory `.` (no build command).

## 🗝️ Treasure box (`treasure.html`)

A locked treasure chest with a love letter that only unlocks on the **6th of every month** (from midnight, on her own phone's clock). On the 6th a golden key appears: she taps it, the lock opens, and the month's letter types itself out. On other days it shows a countdown to the next key, and every letter she has unlocked stays in her collection to re-read.

- Write each month's letter in `LETTERS` at the top of the `<script>` (keyed `"2027-01"`, `"2027-02"`, …). Months without one get `DEFAULT_LETTER`.
- Her first letter (`"2026-12-09"`) opens any day from `WELCOME_FROM` until the first 6th, with all our photos on it. Every monthly letter carries one of the `PHOTOS`.
- Test any month yourself with `treasure.html?peek=2027-03` (or a day: `?peek=2026-12-09`).
