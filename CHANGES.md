# Memory Companion: redesign and new features

`memory-companion-app.zip` is a drop-in replacement for the zip in the repo. It holds the same files as before plus a `fonts/` folder. Everything the app did before still works the same way: three languages, read-aloud, caregiver PIN, editing, photos, text size, dark mode and offline use.

## What changed

- **Icons:** every emoji (🌿👥☀️🖼️💗🔒🔊📞👤🌸☐☑) is replaced by one hand-drawn SVG icon set with a single stroke weight. Icons are hidden from screen readers and from read-aloud.
- **Type:** titles, headings and button names use Eczar, a warm typeface drawn for English and Hindi/Marathi together, so all three languages share one voice. Everything you read in sentences stays in Atkinson Hyperlegible Next, a typeface designed for readers with low vision, set in Noto Sans Devanagari for Hindi and Marathi. The font files are bundled and cached by the service worker, so they work offline. Licences are in `fonts/`.
- **Colour:** the same mauve, cream and sage palette, with tones adjusted so every text pair passes WCAG AA. Body text is about 13:1. Dark mode was retuned to match.
- **Layout:** the screens are no longer stacks of identical pink pills. There is now a clear hierarchy:
  - a brand header, and a softer read-aloud bar that turns solid while speaking;
  - home rows with colour-coded icons, with "I Need Help" as the one strong action;
  - Language and Caregiver in a quiet group at the bottom;
  - Back and Home in a bar that stays at the bottom of the screen on every inner screen.
- **People without a photo** show their initial on a soft tile instead of 👤. The initial comes from CSS, so read-aloud never says it.
- **My Day:** round checkmarks, a sage "Done" state with a label, and small sunrise, sun and moon section icons. Empty time-of-day sections are hidden.
- **Caregiver area:** each section shows how many items it holds. Settings sit in one panel. Remove turns solid red on "Tap again to remove". The edit form previews the current photo. PIN errors appear as an inline alert.
- **Home** shows today's date in the chosen language, to help with orientation.
- Visible keyboard focus everywhere, a gentle entrance on each screen, and no motion when the device asks for reduced motion.
- Added a favicon. The app icon has a cleanly redrawn heart. The service worker cache moved to `mc-v4` and clears the old cache.

## New: Light/dark switch

A sun-and-moon switch sits at the top right of every screen. At first the app follows the phone's own light or dark setting. One tap switches it, and the app remembers the choice. Dark mode text is a little softer than pure white so it does not glare at night, and still far above the contrast needed for low vision. Switching never loses anything typed on the screen.

## New: Medicines & Plans

A new home entry for medicines, appointments and other plans. The caregiver adds them in the caregiver area under **Medicines & Plans**.

- Each item has a name, a type (medicine, appointment or other), a date, a time and a note such as "1 tablet after food".
- **Leave the date empty and the item repeats every day.** That is the setting for daily medicines. Items with a date happen once, and they drop off after that day.
- **Today** lists the daily items and anything dated today, in time order. The person taps an item to tick it off, the same way as in My Day. Ticks reset every day.
- **Coming up** lists dated items, with friendly dates such as "Tomorrow · 1:00 pm".
- The home row shows the next thing due, for example "Next: Evening medicine · 8:00 pm".
- **Due alerts:** while the app is open, a card appears at the top of every screen when an item's time arrives, and the app reads it aloud. The card offers **Done**, which ticks the item, or **Not now**, which hides the card for 15 minutes. The card stops appearing two hours after the set time.
- Limitation: alerts work only while the app is open, for example on a tablet left on the home screen. A web app cannot ring an alarm while it is closed. That would need a native app or a push server, so keep a phone alarm as a backup for medicines that matter.

## New: Talk to Me (companion)

A conversation screen, and the first row on Home, for people who find it hard to tap through menus. The person can ask in one of three ways:

- by **voice**: tap "Tap and speak" and talk;
- by **tapping** a suggested question;
- by **typing** a question.

Every answer is shown in a chat bubble and read aloud. The screen greets the person aloud when it opens.

What it answers, in English, Hindi and Marathi:

- **What day or time is it?**
- **Who is Anita?** and **Who is my son?** It answers with the person's relation and description, plus their card.
- **What do I have to do today?** It lists the routine and today's items, split into done and not done.
- **Did I take my medicine?** It says what is taken and what is still to take. It always adds "if you are not sure, ask Priya before taking any more."
- **What's coming up?** and **When is Anita coming?** It reads from Medicines & Plans.
- **Where is my home?** and **What is my name?** It uses the new "About the person" fields in the caregiver area.
- **I want to call someone.** It shows call buttons. Like the rest of the app, it never dials by itself.
- **I feel worried**, scared or lonely. It gives calm reassurance and offers a call and memories.
- **I fell** or **I'm hurt.** It offers reassurance and call buttons straight away.
- Greetings, "thank you", and "show me a memory".

How it works, and why:

- It is **not a chatbot or a large language model**. It recognises the kinds of question above from key words in all three languages, then answers only from what the caregiver entered. For someone with memory loss that is a safety feature: it cannot invent a person, a dose or a date. When it doesn't understand, it says so and points to the suggested questions.
- **Free with no API keys.** Everything runs in the browser, and answers work offline.
- **Voice input** uses the browser's built-in speech recognition. It is free and needs no key, but in Chrome on Android the audio goes to Google's speech service, so it needs internet. Without internet, or on browsers without speech recognition, such as Firefox, the suggested questions and the typing box still work.
- To teach it new phrasings, add words to the `KW` lists in `index.html`.
- **About the person** (caregiver area) holds the person's name and home address, which the companion uses for "What is my name?" and "Where is my home?".

## Files

| File | Status |
|---|---|
| `index.html` | redesigned; plus Medicines & Plans, due alerts, Talk to Me and About the person. Existing saved data is kept. |
| `sw.js` | caches the fonts; cache `mc-v4` |
| `manifest.webmanifest` | colours updated |
| `icon-192.png`, `icon-512.png` | redrawn |
| `fonts/*` | new (about 290 KB; SIL Open Font License) |

Atkinson writes zero with a slash (`0`) on purpose, so it is never confused with the letter O. That is why the placeholder number `00000 00000` looks unusual.
