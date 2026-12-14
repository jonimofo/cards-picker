# Touille-cul

A shared card picker for the table: every phone sees the same draws live, through Firebase.
The whole app is `index.html`; the game is stored in the Firebase Realtime Database and guarded
by `database.rules.json`.

## Random picks

Everything picked at random follows the same rule as the cards:

| What | Rule |
|---|---|
| Cards | Never twice in a game, unless "Remettre les cartes tirées" is on |
| Phrases | None repeats before all have come up; never the same twice in a row |
| Sound clips | Same as phrases; a clip replaces the phrase on 1 draw in `SOUND_ODDS` |
| Deck photos (Max) | Same as phrases; the edge the photo peeks from follows the same rule |

- Phrases and clips are picked when the card is drawn and stored with the draw, so every phone
  shows the same one.
- Deck photos are not stored: each game shuffles them from its start time, so every phone computes
  the same photo for the same draw.

## Adding content

- **Phrase:** one line in `phrases.txt`. Empty lines and lines starting with `#` are skipped.
- **Sound clip:** the `.mp3` in `sounds/`, then one line `file.mp3 | Title` in `sounds.txt`.
  File names use lowercase letters, digits, `_` or `-`, as the database rules require.
- **Deck:** the photos as `webp` with a transparent background in their own folder, then one entry
  in `DECKS` in `index.html`.

## Settings per phone

Réglages holds the deck (Classique or Max, Max by default) and the sound switch. The sun/moon
button switches the theme. All three are kept in the phone's browser, not shared.
