 # MyNotes – Personal Notes Application

A minimalist, browser-based note-taking application designed to make writing, organizing, and managing personal notes simple and convenient.

Built with **HTML, CSS, and Vanilla JavaScript**, MyNotes offers a distraction-free writing experience with a dotted monograph-inspired interface.

\<p align="center">   \<a href="[https://prriyayadav.github.io/notes/](https://prriyayadav.github.io/notes/)">     \<strong>Explore Live Demo →\</strong>   \</a> \</p>

---

## Dashboard Preview

\<p align="center">   \<img src="assets/screenshot/dashboard.png" alt="MyNotes application dashboard showing the note editor, folders, colors, and formatting tools" width="100%"> \</p>

## Overview

MyNotes is a client-side note-taking application that allows users to create, edit, organize, and customize their notes directly in their web browser.

It uses IndexedDB for local data storage, allowing users to manage their notes without creating an account or relying on a centralized online database.

## Features

### Note Management

- Create, edit, and delete notes.
- Automatically save changes.
- Pin important notes.
- Mark notes as favorites.
- Move deleted notes to trash and restore them.

### Organization

- Organize notes into folders.
- Add and manage tags.
- Search through notes.
- Customize note colors.

### Writing Experience

- Rich-text formatting.
- Checklist support.
- Image attachments.
- Adjustable text size.
- Font customization.
- Line-spacing settings.

### Appearance and Customization

- Minimalist dotted monograph-inspired interface.
- Light and dark mode.
- Multiple note color options.
- Customizable typography and writing preferences.

### Data Management

- Store notes locally using IndexedDB.
- Download notes as a JSON backup.
- Restore notes from an existing backup.
- No account registration required.

## Live Demo

Try MyNotes directly in your browser:

[**Open MyNotes – Live Application**](https://prriyayadav.github.io/notes/)

No installation or account registration is required.

## Technology Stack

| Technology   | Purpose                                |
| ------------ | -------------------------------------- |
| HTML5        | Application structure                  |
| CSS3         | Styling, layout, and responsive design |
| JavaScript   | Application functionality              |
| IndexedDB    | Local database and note storage        |
| Canvas API   | Image resizing                         |
| DOMPurify    | Sanitizing user-generated HTML         |
| Google Fonts | Typography                             |

## Getting Started

### Prerequisites

- A modern web browser.
- Git (optional).
- Internet connection for externally loaded fonts and DOMPurify.

### Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/prriyayadav/notes.git
   ```

2. Navigate to the project directory:

   ```bash
   cd notes
   ```

3. Open `index.html` in your browser.

Alternatively, use the Live Server extension in Visual Studio Code to run the application locally.

## Data Storage and Privacy

MyNotes is designed to store notes locally in the user's browser using IndexedDB.

**Important considerations:**

- Notes are not automatically synchronized between devices.
- Notes are not stored in a centralized online database.
- Clearing browser data may permanently remove locally stored notes.
- Users should download backups regularly to protect their data.
- Exported JSON backups can be used to restore previously saved notes.

The application does not require account registration.

## Project Structure

```text
notes/
│
├── index.html
├── README.md
├── .nojekyll
│
└── assets/
    └── screenshots/
        └── dashboard.png
```

## Future Improvements

Potential enhancements for future versions:

- [ ] Keyboard shortcuts.
- [ ] Export notes to PDF.
- [ ] Import and export individual notes.
- [ ] Improved accessibility.
- [ ] Additional customization options.
- [ ] Optional encrypted backup support.
- [ ] Optional cross-device synchronization.

## Limitations

- Notes are stored locally in the current browser.
- Cross-device synchronization is not currently supported.
- Browser storage can be lost if the user clears site data.
- External resources such as fonts and DOMPurify require an internet connection.

## Contributing

Contributions, suggestions, and bug reports are welcome!

If you would like to contribute:

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Test the application.
5. Submit a pull request describing your changes.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting significant changes.

## License

This project is distributed under the MIT License. See [LICENSE](LICENSE) for details.

## Author

**Priya Yadav**

Computer Applications Student | Aspiring Software Developer

- GitHub: [@prriyayadav](https://github.com/prriyayadav)
- Project: [MyNotes](https://prriyayadav.github.io/notes/)

---

\<p align="center">
&#x20; Built with HTML, CSS and JavaScript.
\</p>
