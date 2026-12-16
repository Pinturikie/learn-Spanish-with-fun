# Learn Spanish with fun · ესპანური თამაშით

უფასო, ღია კოდის აპი ტურისტული ესპანურის სასწავლად ქართულენოვანთათვის.
A free, open-source app for Georgian speakers learning tourist-level Spanish.

**▶ თამაში / Play:** https://pinturikie.github.io/Spanish-games/

## რა არის შიგნით

- 7 თემა, ~160 სიტყვა: სურათი, ქართული თარგმანი, გამოთქმა ქართული ასოებით და რჩევები, როგორ ლაპარაკობენ ნეიტივები
- 7 თამაში: ბარათები, ქვიზი, მოსმენა, წყვილები, სიტყვის აწყობა, აკრეფა, სწრაფი რაუნდი
- ჭკვიანი გამეორება [FSRS](https://github.com/open-spaced-repetition/ts-fsrs) ალგორითმით (იგივე, რასაც Anki იყენებს)
- საკუთარი სიტყვების დამატება, 7-დღიანი სერია, პარამეტრები
- მუშაობს ინტერნეტის გარეშეც და შეიძლება ტელეფონზე აპად დაყენება (PWA)

პროგრესი ინახება მხოლოდ შენს ბრაუზერში (localStorage). ხმას ბრაუზერის ჩაშენებული ესპანური ხმა კითხულობს.

## ტელეფონზე დაყენება

- **Android (Chrome):** გახსენი ბმული → მენიუ ⋮ → „Add to Home screen“ / „Install app“
- **iPhone (Safari):** გახსენი ბმული → Share → „Add to Home Screen“

## How it works (for developers)

A single static page, no build step: `index.html` holds the vocabulary (`TOPICS`), styles and game logic.
Add words by editing the `TOPICS` lines: `español | ქართული | emoji | pronunciation | native tip`.

- `manifest.webmanifest`, `sw.js`, `icons/`: installable PWA with offline cache
- `vendor/ts-fsrs-6.0.1.umd.js`: [ts-fsrs](https://github.com/open-spaced-repetition/ts-fsrs) (MIT), bundled for offline use

Run locally: `python3 -m http.server` and open http://localhost:8000.

The PWA can be wrapped for Google Play with [Bubblewrap / PWABuilder](https://www.pwabuilder.com/) and for the App Store with [Capacitor](https://capacitorjs.com/).

## License

MIT, see [LICENSE](LICENSE).
