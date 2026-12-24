# My Notes

A simple notes app with a dotted monograph-style design, built with HTML, CSS and vanilla JavaScript.

## Runs only in your browser

There is no server, account or database online. Your notes are saved in **your own browser** (IndexedDB) on your own device.

- Notes don’t sync between devices or browsers.
- Clearing browser data can delete them.
- Use **Download backup** regularly, and **Restore backup** to bring notes back.

## Features

- Note colors, pictures and checklists
- Folders, tags and search
- Pin, favorite and trash with restore
- Text formatting and autosave
- Text size, font and line spacing settings
- Backup and restore as a JSON file

## Tech used

- HTML, CSS, JavaScript
- IndexedDB for storage
- Canvas API for resizing pictures
- DOMPurify for cleaning note content
- Google Fonts

An internet connection is needed to load the fonts and DOMPurify.

## Run it

Open `index.html` in a browser, or host it with GitHub Pages (**Settings → Pages → main → / (root)**).

## Files

- `index.html`: the whole app
- `README.md`: this description
- `.nojekyll`: tells GitHub Pages to skip Jekyll processing
