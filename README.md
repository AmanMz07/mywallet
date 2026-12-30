# MyWallet

MyWallet is a personal wallet and expense tracker web app. It helps you track income and expenses across multiple accounts, set budgets and savings goals, and see where your money goes — all in the browser, with data stored locally on your device.

## Features

- Dashboard with total balance, income, expenses, and savings
- Multiple accounts (Cash, Bank, UPI, Savings, Credit Card, and custom accounts) with transfers between them
- Add, edit, delete, search, and filter transactions by type, account, and category
- Monthly budgets by category with progress bars and over-budget warnings
- Savings goals with target amounts, deadlines, and progress tracking
- Recurring transactions (daily, weekly, monthly, yearly)
- Reports with monthly income vs. expense charts and category breakdowns (Chart.js)
- 4-digit PIN lock, dark mode, and multiple currency options (INR, USD, EUR, GBP, JPY)
- Export transactions to CSV and full data backup/restore as JSON
- Works offline as a progressive web app (service worker) and stores data in browser local storage

## Tech Stack

- HTML
- CSS
- JavaScript (vanilla, no build step)
- Chart.js for charts

## How to Run

Clone the repository and open `index.html` in your browser:

```bash
git clone https://github.com/AmanMz07/mywallet.git
cd mywallet
```

Then open `index.html`, or serve the folder locally (for example with `python3 -m http.server`) and visit the local address in your browser. Serving locally also enables the service worker for offline use.

## Contributing

Contributions are welcome! Please open an issue to report bugs or suggest features, and feel free to submit a pull request with improvements.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
