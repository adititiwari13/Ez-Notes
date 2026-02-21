# Ez Notes

Ez Notes is a simple, modern, and responsive note-taking web application. It allows users to create, edit, and delete notes, with all data stored locally in the browser. The app features a clean UI, dark/light theme toggle, and a modal dialog for note management.

---

## Features

- **Add, Edit, Delete Notes**: Manage your notes easily with a user-friendly interface.
- **Persistent Storage**: Notes are saved in your browser's localStorage.
- **Dark/Light Theme**: Toggle between dark and light modes.
- **Responsive Design**: Works well on desktop and mobile devices.

---

## Project Workflow

### 1. Application Initialization
- On page load (`DOMContentLoaded`):
  - The app applies the stored theme (dark/light) from localStorage.
  - Loads notes from localStorage and renders them in the main grid.
  - Sets up event listeners for the note form and theme toggle button.

### 2. Adding a Note
- User clicks the "+ Add notes" button.
- A modal dialog opens with empty fields for title and content.
- User fills in the form and clicks "Save Note".
- The note is added to the top of the notes array, saved to localStorage, and the UI updates.

### 3. Editing a Note
- User clicks the edit button on a note card.
- The modal dialog opens, pre-filled with the note's title and content.
- User updates the fields and clicks "Save Note".
- The note is updated in the array and localStorage, and the UI refreshes.

### 4. Deleting a Note
- User clicks the delete button on a note card.
- The note is removed from the array and localStorage, and the UI updates.

### 5. Theme Toggle
- User clicks the theme toggle button (🌙/☀️).
- The app toggles between dark and light themes, saving the preference in localStorage.

### 6. Empty State
- If there are no notes, an empty state message and a prompt to add the first note are displayed.

---

## File Structure

- `index.html` — Main HTML structure and modal dialog.
- `style.css` — Responsive, modern styles with dark/light theme support.
- `app.js` — All application logic: CRUD operations, theme handling, and UI rendering.

---

## How to Run

1. Clone or download the repository.
2. Open `index.html` in your browser.
3. Start taking notes!

---

## Screenshots

> _Add screenshots here if desired._

---

## License

MIT License

---

## Credits

- Designed and developed by [adititiwari13](https://github.com/adititiwari13)
