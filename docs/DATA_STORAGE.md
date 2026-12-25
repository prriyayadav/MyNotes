# Data Storage

## Overview

MyNotes uses IndexedDB to store application data locally in the user's browser.

## How It Works

- Notes are stored in the browser's local database.
- Data remains available when the user revisits the application in the same browser, subject to browser storage policies.
- Notes are not automatically synchronized across devices.
- The application provides JSON backup and restore functionality.

## Backup Recommendations

Users should periodically download a backup of their notes.

## Important

Clearing browser site data or losing access to the browser's stored database may result in data loss. Exported backups should be kept in a safe location.

