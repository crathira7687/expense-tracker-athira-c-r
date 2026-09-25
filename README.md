# Expense Tracker

A simple web-based Expense Tracker built with HTML, CSS, and JavaScript. It lets you record income and expense transactions, view totals, filter your history, and edit or delete entries. All data is saved in the browser's Local Storage, so it stays available after a page refresh.

## Features

- Add an income or expense transaction with amount, category, date, and description
- Edit or delete any existing transaction
- View total income, total expenses, and current balance
- Filter transactions by type (income/expense) or by category
- Data persists across page refreshes using browser Local Storage
- Responsive layout that works on both desktop and mobile screens

## How to Run

This is a single self-contained HTML file — no build tools, servers, or dependencies are required.

1. Clone or download this repository.
   ```bash
   git clone https://github.com/<your-username>/expense-tracker-candidate-name.git
   ```
2. Open the project folder.
   ```bash
   cd expense-tracker-candidate-name
   ```
3. Open `expense-tracker.html` directly in any modern web browser (Chrome, Firefox, Edge, Safari).
   - Double-click the file, or
   - Right-click → Open with → your browser of choice.

That's it — the app runs entirely in the browser, with no installation needed.

## Project Structure

```
expense-tracker-candidate-name/
├── expense-tracker.html   # Full application (HTML + CSS + JavaScript in one file)
└── README.md              # This file
```

## Notes

- Data is stored locally in your browser (Local Storage), so it is specific to the browser/device you use it on and is not shared or synced anywhere.
- To reset all data, clear your browser's Local Storage for this page, or open the file in a private/incognito window.
