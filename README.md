# Personal Book Library Manager

A simple, persistent, and responsive web application to manage your personal book collection. This application allows you to catalogue books, track borrowing history, and organize your library with ease.

## 🚀 Features

*   **Book Management**: Easily add new books with details like title, author, category, and cover image.
*   **Borrowing Tracker**: Keep track of who has your books. Mark books as "Borrowed" or "Available" and view a detailed history of borrowers and dates.
*   **Search & Filter**: Quickly find books by searching for titles or authors, and filter your collection by category or availability status.
*   **Persistent Storage**: All data is saved locally in your browser's `localStorage`, ensuring your library is safe even after a refresh.
*   **Dark/Light Mode**: Toggle between a clean light theme and a sleek dark theme for comfortable viewing in any lighting.
*   **Responsive Design**: A modern, grid-based layout that works perfectly on desktop, tablet, and mobile devices.

## 🛠️ Tech Stack

This project is built using pure, vanilla web technologies with no external framework dependencies:

*   **HTML5**: Semantic markup for structure and accessibility.
*   **CSS3**: Custom styling using CSS Variables (Custom Properties) for theming, Flexbox & Grid for layout, and keyframe animations.
*   **JavaScript (ES6+)**: specialized logic for state management, DOM manipulation, and local persistence.
*   **Fonts**: 'Inter' and 'Poppins' from Google Fonts.

## 📦 Usage

1.  **Clone or Download** the repository.
2.  **Open `index.html`** in any modern web browser.
3.  **Start managing** your library:
    *   Click **Add Book** to insert a new entry.
    *   Use the **Theme Toggle** (Sun/Moon icon) to switch themes.
    *   Click **Borrow** on a book card to loan it out.
    *   Click the **History** (Clock icon) to see past borrowers.

## 📂 Project Structure

```
book-antigravity/
├── index.html      # Main HTML structure
├── styles.css      # All styling and theming logic
├── app.js          # Application logic and storage handling
└── README.md       # Project documentation
```
