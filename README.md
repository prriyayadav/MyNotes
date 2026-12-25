# MyNotes – Personal Notes Application

<p align="center">
  <strong>A little space for every thought.</strong>
  <br>
  A minimalist, browser-based note-taking application designed to make writing, organizing, and managing personal notes simple and convenient.
  <br><br>
  <a href="https://prriyayadav.github.io/notes/">
    <img src="https://img.shields.io/badge/EXPLORE%20LIVE%20DEMO-16A36A?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Live Demo">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/IndexedDB-4479A1?style=flat-square" alt="IndexedDB">
  <img src="https://img.shields.io/badge/License-MIT-16A36A?style=flat-square" alt="MIT License">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active%20Development-8B5CF6?style=flat-square" alt="Development Status">
  <img src="https://img.shields.io/badge/Platform-Web-0EA5E9?style=flat-square" alt="Web Platform">
  <img src="https://img.shields.io/badge/Storage-Local%20First-E09F3E?style=flat-square" alt="Local Storage">
</p>

---

## Dashboard Preview

![MyNotes Dashboard](assests/screenshot/dashboard.png)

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

### Technologies Used

<p>
  <img src="https://skillicons.dev/icons?i=html,css,js" alt="HTML CSS JavaScript" />
</p>

---

## Live Demo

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

Your notes remain under your local browser storage rather than being uploaded to a centralized notes server.

---

## Project Structure

```text
notes/
│
├── index.html
├── README.md
├── LICENSE
├── .nojekyll
│
└── assets/
    └── screenshots/
        └── dashboard.png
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

If you would like to contribute:

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Test the application
