# Project 3 — Primeape Pokepal DevTools

A Primeape-themed pet game for the CIT384 project. Feed and train Primeape to
become the best Pokémon there ever was. Give it a nickname and listen to its
cry.

## Run the project

Serve this folder over HTTP so Chrome can show a real 404 for the missing image.
In VS Code, open this folder and use **Open with Live Server** on `index.html`
if the Live Server extension is installed. If you have Python, you can instead
run `py -m http.server 8000` in this folder and visit `http://localhost:8000/`.
The page needs internet access to load jQuery.

In Chrome, press **Ctrl+Shift+J** and open **Project 3 DevTools practice**
below the pet dashboard. The [PDF](assets/Project-3-DevTools.pdf)
explains the controls and lists the evidence to capture.

## Controls

- **Treat** increases happiness and weight.
- **Play** increases happiness and decreases weight.
- **Train** decreases happiness and weight.
- At 90 lbs, Primeape feels sad and sluggish; training it below that threshold
  restores its usual mood.
- Play Primeape's cry
- Enter a nickname and choose **Set name** to rename your partner.

Weight and happiness cannot fall below zero, and happiness is capped at 100.

## jQuery methods

These two methods are used in addition to the starter-code methods:

- [`.val()`](https://api.jquery.com/val/) reads the nickname input, and sets it
  to an empty string after a nickname is accepted.
- [`.removeClass()`](https://api.jquery.com/removeClass/) removes the previous
  status-message color classes before the new message receives its current
  positive or warning style.
