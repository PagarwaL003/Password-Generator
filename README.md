# Password Generator

A random password generator built with vanilla JavaScript. Choose a length and the character sets
to include, and it builds a password, rates its strength and copies it to the clipboard in one click.

## Features

- **Adjustable length** with a slider
- **Character sets:** uppercase, lowercase, numbers and symbols, in any combination
- **Guaranteed coverage:** every selected character set appears at least once, then the password is shuffled
- **Strength indicator** based on length and variety
- **Copy to clipboard** with confirmation

## Tech stack

HTML5 · CSS3 · JavaScript (ES6+) · Clipboard API

## Run locally

No build step is needed: open `index.html` in a browser, or serve the folder:

```bash
git clone https://github.com/PagarwaL003/Password-Generator.git
cd Password-Generator
python -m http.server 8000
```

Then open http://localhost:8000.

## Project structure

```text
Password-Generator/
├── index.html   # Layout and controls
├── styles.css   # Styling
└── script.js    # Generation, shuffling, strength rating and copy
```

> This is a learning project. It uses `Math.random()`; for passwords that protect real accounts,
> use a password manager, which draws from a cryptographically secure source.
