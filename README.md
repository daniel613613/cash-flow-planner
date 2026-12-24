# Cash Flow Planner

A simple budgeting tool: add your accounts, income and expenses, then allocate where each pound goes.

Everything runs in your browser. There is no server and no backend. Your data is stored in your browser's `localStorage` and never leaves your device.

## Features

- Accounts, income, expenses, transfers between accounts
- Ma'aser calculator (percentage or fixed amount, per income)
- Allocate account balances to cover specific expenses
- Frequencies: monthly, weekly, one-off, recurring
- Split one expense across several categories
- Search bars on the income and expense lists
- Summary tab with a 6-month income vs expenses bar chart
- Export and import all data as JSON, plus an HTML report
- Light and dark mode, custom currency and categories

## Use it

**Option 1: open the file.** Download `index.html` and double-click it.

**Option 2: GitHub Pages.** In the repo go to Settings, then Pages, set the source to the `main` branch, root folder. Your app will be at `https://<your-username>.github.io/cash-flow-planner/`. (GitHub Pages on a free account needs the repo to be public. The repo holds only code, not your financial data.)

**Option 3: desktop app (Windows or Linux).**

```bash
npm install
npm start            # run it
npm run build        # Windows portable .exe
npm run build:linux  # Linux AppImage
```

## Your data

Data lives in the browser or app you used, so each place you open the app has its own separate data. To move data between devices, use Export on one and Import on the other. Back up regularly.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app (HTML, CSS and JavaScript in one file) |
| `main.js`, `package.json`, `icon.png` | Electron wrapper for the desktop version |
