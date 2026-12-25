# MyNotes – Personal Notes Application

**A little space for every thought.**

A minimalist, browser-based note-taking application designed to make writing, organizing, and managing personal notes simple and convenient.

[![Live Demo](https://img.shields.io/badge/EXPLORE_LIVE_DEMO-16A36A?style=for-the-badge&logo=googlechrome&logoColor=white)](https://prriyayadav.github.io/notes/)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![IndexedDB](https://img.shields.io/badge/IndexedDB-4479A1?style=flat-square)
![MIT License](https://img.shields.io/badge/License-MIT-16A36A?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Web-0EA5E9?style=flat-square)

---

## Dashboard Preview

![MyNotes Dashboard](assests/screenshot/dashboard.png)

*The MyNotes workspace featuring note organization, rich-text editing, customizable colors, and a minimalist dotted interface.*

---

## About MyNotes

**MyNotes** is a lightweight, browser-based personal note-taking application built using HTML, CSS, and Vanilla JavaScript.

Inspired by the simplicity of monograph notebooks, it combines a dotted-paper aesthetic with practical digital note-taking features.

Users can create, edit, organize, and customize their notes in one place. The application uses IndexedDB to store notes locally in the browser, without requiring account registration or a centralized online database.

## Features

### Note Management
- Create, edit, and delete notes.
- Automatically save changes.
- Pin important notes.
- Mark notes as favorites.
- Move notes to trash and restore them.

### Organization
- Create and manage folders.
- Add tags to notes.
- Search and find notes.
- Customize individual note colors.

### Writing and Editing
- Rich-text formatting.
- Heading and normal text styles.
- Bulleted lists and checklists.
- Add pictures to notes.
- Highlight important text.
- Customize font size and typography.
- Adjust line spacing.

### Appearance and Customization
- Minimalist dotted monograph-inspired interface.
- Light mode and dark mode.
- Multiple note color options.
- Customizable writing preferences.

### Backup and Data Management
- Local data storage using IndexedDB.
- Download notes as JSON backup files.
- Restore notes from existing backups.
- No account registration required.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and interface design |
| Vanilla JavaScript | Application functionality |
| IndexedDB | Browser-based data storage |
| Canvas API | Image resizing |
| DOMPurify | HTML sanitization |
| Google Fonts | Typography |

---

## Live Application

Experience MyNotes directly in your browser.

**[Open MyNotes – Live Application](https://prriyayadav.github.io/notes/)**

No installation or account registration is required.

---

## Getting Started

### Prerequisites

- A modern web browser.
- Git (optional).
- Internet connection for externally loaded fonts and DOMPurify.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/prriyayadav/notes.git
```

**2. Navigate to the project directory**

```bash
cd notes
```

**3. Launch the application**

Open `index.html` in your browser.

Alternatively, use the Live Server extension in Visual Studio Code.

---

## Data Storage and Privacy

MyNotes uses IndexedDB to store notes locally in the user's browser.

**Important information:**

- Notes are stored in the browser where they were created.
- Notes do not automatically synchronize across devices.
- No centralized online database is used for note storage.
- Clearing browser site data may result in permanent data loss.
- Regular backups are recommended.
- JSON backup files can be used to restore previously exported notes.

Your notes remain in local browser storage rather than being uploaded to a centralized notes server.

---

## Project Structure

```text
notes/
│
├── index.html
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── CHANGELOG.md
├── SECURITY.md
├── .gitignore
├── .nojekyll
│
├── assets/
│   └── screenshot/
│       └── dashboard.png
│
└── docs/
    ├── USER_GUIDE.md
    ├── DATA_STORAGE.md
    └── FAQ.md
```

---

## Future Improvements

Ideas for future development:

- [ ] Keyboard shortcuts.
- [ ] PDF export functionality.
- [ ] Individual note import and export.
- [ ] Enhanced accessibility.
- [ ] Additional customization options.
- [ ] Optional encrypted backups.
- [ ] Optional cross-device synchronization.

---

## Contributing

Contributions, suggestions, and bug reports are welcome!

If you would like to contribute to MyNotes:

1. Fork the repository.
2. Create a new branch for your changes.
3. Make your modifications.
4. Test the application.
5. Submit a pull request describing your changes.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a contribution.

---

## License

This project is licensed under the **MIT License**.

You are free to use, modify, and distribute this software according to the terms of the license.

See the [LICENSE](LICENSE) file for details.

---

## Author

**Priya Yadav**

Computer Applications Student | Aspiring Software Developer

- GitHub: [@prriyayadav](https://github.com/prriyayadav)
- Project Repository: [MyNotes](https://github.com/prriyayadav/notes)
- Live Application: [MyNotes – Live Demo](https://prriyayadav.github.io/notes/)

---

<p align="center">

**Made with HTML, CSS and JavaScript.**

*A little space for every thought.*

</p>
