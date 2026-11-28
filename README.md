# SpellCat — Mimi's Library

A single-file spelling and writing companion. Mimi, an animated cat, reads words aloud, lip-syncs as she talks, and guides you through spelling practice, typing, essays and a dictionary. No installation and no server: open `SpellCat_Mimi_Animated.html` in a modern browser.

## Features

**Spelling Tutor** — five activities, all drawing from an embedded offline word shelf of 117,467 spellings:

| Activity | What you do |
| --- | --- |
| Listen and Spell | Hear a word (normal or slow, or in a sentence) and type it |
| Missing Letters | Fill in the hidden letters of a word |
| Word Scramble | Unscramble the letters |
| Correct the Cat | Spot and fix Mimi's typo (swapped, doubled, missing or wrong letters) |
| Dictation Challenge | Hear a sentence and type the missing word |

- **Word shelf controls:** choose *Everyday words* (about 23,000 common words, names and adult words filtered out), *Entire shelf* (every spelling, with a safety blocklist still applied), or *Starter list only*. You can also choose a length (short 4–6, medium 7–9, long 10+).
- Hints, a "Word Clinic" explanation after mistakes, and a **Skip word** button that removes odd words for good.
- Words you miss are collected in your notebook for review.

**Other pages:** Typing Test, Essay Tutor (with offline spell suggestions), Dictionary, My Notebook, My Progress, Word of the Day.

**Mimi**
- Continuous mouth animation: the mouth opens by degrees, follows the loudness and tone of her recorded sounds, and follows the letters of spoken text.
- Speech is delivered sentence by sentence with pauses and question/exclamation pitch.
- Voice picker, Slow / Normal / Quick speed, volume, and an on/off switch.

**Theme studio** (rainbow button, bottom-left)
- Background image on/off.
- Hide interface (Esc brings it back).
- Colour wheel with a brightness slider, six presets, and a reset button.

## Getting started

1. Download `SpellCat_Mimi_Animated.html`.
2. Open it in Chrome, Edge, Safari or Firefox.
3. Click anywhere once so the browser allows sound, then pick an activity.

Everything is inside the one file, including the word list, Mimi's sprites, her recorded voice pack and the background.

## Works offline vs. needs internet

- **Offline:** all five activities, the word shelf, spell suggestions, Mimi's animation and recorded sounds, progress tracking and theming.
- **Online (optional):** real word meanings in hints and the dictionary page (from `api.dictionaryapi.dev`), and recorded pronunciation when your device has no speech voice.
- **Device-dependent:** spoken words and sentences use your browser's built-in voices, so voice quality varies. Voice input (the microphone buttons) needs a browser that supports speech recognition, such as Chrome or Edge.

## Your data

Progress, saved words, skipped words, voice settings and theme choices are stored only in your browser's `localStorage` (keys `spellcat-v1`, `spellcat-voice-v2`, `spellcat-theme-v1`). Nothing is uploaded. Clearing site data resets them.

## How it's built

One HTML file with inline CSS and JavaScript, no dependencies.

- `#embedded-wordbank` — the 117,467 words, one per line, alphabetical.
- `#shelf-ev` and `#shelf-bl` — compact bitsets marking everyday words and blocked words.
- `ShelfGen` — generates tasks for each activity from the shelf.
- `Mimi` — canvas sprite animation, blinking, moods and the lip-sync engine.
- `Voice` — recorded cues, speech synthesis, chunked delivery, voice settings.
- Theme studio — a small script at the end of the file.

## Troubleshooting

- **No sound:** click the page once, check the Voice switch and volume, and make sure your device has an English speech voice.
- **Names or odd words show up:** use *Everyday words*, or press *Skip word*.
- **Meanings missing in hints:** the shelf has no definitions, so meanings appear only when you're online.
- **Interface disappeared:** press Esc, or open the theme button and turn off *Hide interface*.
