# Happy Diwali

A Diwali greeting page with a full-screen fireworks animation behind the message “Happy Diwali — Wishing you a festival of lights.”

## Features

- Animated fireworks across the whole page, with sound enabled
- A simple centred greeting

## Built with

- HTML
- CSS
- JavaScript with jQuery and the `jquery.fireworks.js` plugin included in this repository

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The greeting and the fireworks setup. |
| `style.css` | Page and greeting styling. |
| `jquery.fireworks.js` | The fireworks animation plugin. |

## Run it

Serve the folder locally (the page loads jQuery from a CDN, so an internet connection is needed):

```bash
python3 -m http.server
```

Then visit `http://localhost:8000`.

Note: `index.html` loads jQuery over `http://`, which browsers may block as mixed content on an `https://` page — switching that script URL to `https://` fixes it.

## Author

Priyansh Liya — [Priyansh-0-1](https://github.com/Priyansh-0-1)
