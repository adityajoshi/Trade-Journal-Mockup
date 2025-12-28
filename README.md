# Trade Journal Mockup

A simple HTML/CSS/JavaScript mockup for a trade journal application, featuring OAuth login, dashboard, trade management, portfolio overview, and analytics.

## Features

- **OAuth Login**: Simulated login with Google, GitHub, and Facebook buttons that redirect to the dashboard.
- **Dashboard**: Overview with summary cards, recent trades, and navigation to other sections.
- **Open Trades**: View and manage open positions, add new trades via a modal form.
- **Closed Trades**: History of completed trades with profit/loss details.
- **Portfolio**: Holdings table with market values, gains/losses, and percentages.
- **Analytics**: Strategy performance table showing which strategies are profitable.
- **Logout**: Redirects back to the login page.

## Pages

- `index.html`: Login page
- `dashboard.html`: Main dashboard
- `open-trades.html`: Open trades management
- `closed-trades.html`: Closed trades history
- `portfolio.html`: Portfolio holdings
- `analytics.html`: Strategy analytics

## How to Run

1. Ensure you have Python 3 installed.
2. Navigate to the project directory: `cd /path/to/trade_journal`
3. Start the HTTP server: `python3 -m http.server 8000`
4. Open your browser and go to `http://localhost:8000`
5. Click on a login button to access the dashboard.

## Technologies Used

- HTML5
- CSS3
- JavaScript (vanilla)

## Notes

This is a frontend mockup only. No backend, database, or real authentication is implemented. All data is static and for demonstration purposes. The server is for serving static files locally.

## License

N/A - Mockup project