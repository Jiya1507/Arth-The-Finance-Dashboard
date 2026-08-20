# Arth · Indian Personal Finance Dashboard

Arth is a modern, responsive personal finance dashboard designed for everyday users in India.

It gives users a simple way to monitor their financial health, understand spending patterns, track savings goals, review transactions, plan upcoming payments, and convert currencies.

> Arth means “wealth” or “meaning” in Sanskrit and several Indian languages.

## Preview

Arth presents personal finance information through a calm, approachable dashboard interface instead of complex financial tables.

The dashboard includes:

- Total balance overview
- Monthly income and expense tracking
- Investment value monitoring
- Cash-flow visualisation
- Category-wise spending analysis
- Smart financial insights
- Savings goal progress
- Upcoming payment reminders
- Recent transaction history
- INR-based currency conversion
- Responsive navigation for mobile and desktop

## Features

### Financial overview

The dashboard displays key financial metrics for the selected period:

- Total balance
- Income
- Expenses
- Investments
- Month-on-month percentage changes

### Cash-flow analytics

Arth uses Chart.js to visualise:

- Six-month income versus expense trends
- Spending distribution by category
- Budget utilisation progress

### Smart insights

The dashboard highlights potentially useful financial signals, including:

- Increased dining expenditure
- Savings percentage
- Investment or SIP performance
- Areas that may require user attention

### Savings goals

Users can view progress towards financial goals such as:

- Emergency fund
- Travel plans
- New laptop or other major purchases

Each goal includes the current amount, target amount, and completion percentage.

### Upcoming payments

The upcoming payments section helps users keep track of bills due within the next 14 days.

Example payment categories include:

- Electricity
- Broadband
- Credit card bills

### Transaction history

Recent activity is displayed in a responsive table containing:

- Transaction name
- Category
- Date
- Amount
- Income or expense status

### Currency converter

The built-in converter supports:

- INR
- USD
- EUR
- GBP
- JPY

It includes:

- Amount conversion
- Currency swapping
- Currency symbols
- Conversion rate display
- Instant recalculation

> Exchange rates in this prototype are static demonstration values and should not be used for live financial decisions.

## Technology Stack

- HTML5
- CSS3
- Vanilla JavaScript
- Chart.js
- Font Awesome
- AOS — Animate On Scroll
- Google Fonts — Plus Jakarta Sans

## Project Structure

This project is currently implemented as a single-page HTML prototype.

```text
arth-finance-dashboard/
├── index.html
└── README.md
```

The `index.html` file contains:

- Page structure
- Component styling
- Chart configuration
- Navigation interactions
- Currency conversion logic
- Toast notifications
- Responsive behaviour

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/arth-finance-dashboard.git
```

### 2. Open the project directory

```bash
cd arth-finance-dashboard
```

### 3. Run the project

You can open `index.html` directly in a browser.

For a better development experience, use a local server.

#### Using VS Code Live Server

1. Open the project in Visual Studio Code.
2. Install the Live Server extension.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

#### Using Python

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Design System

Arth uses a warm, approachable visual language designed to make personal finance feel less intimidating.

### Colour palette

- Warm cream background
- Soft blush pink
- Muted lavender blue
- Sage green
- Warm amber
- Neutral brown typography

### Typography

The project uses Plus Jakarta Sans for a modern and readable interface.

### Design principles

- Simple financial language
- Clear visual hierarchy
- Friendly and non-intimidating presentation
- Responsive layout
- Accessible colour contrast where possible
- Visual feedback for interactive actions
- Financial information presented in small, understandable sections

## Responsive Behaviour

The interface adapts to different screen sizes:

- Desktop layout with a fixed sidebar
- Collapsible sidebar on smaller screens
- Two-column analytics layout on desktop
- Single-column analytics layout on mobile
- Responsive KPI cards
- Horizontally scrollable transaction table
- Mobile-friendly currency converter
- Reduced-motion support for users who prefer less animation

## Interactions

The prototype includes the following interactions:

- Sidebar navigation
- Mobile menu toggle
- Section scrolling
- Period selector cycling through time ranges
- Toast notifications
- Animated progress bars
- Chart animations
- Currency conversion
- Currency swapping
- Button hover states
- AOS scroll animations

## Sample Dashboard Data

The current prototype uses static sample data for demonstration.

Example values include:

- Total balance: ₹2,45,620
- Monthly income: ₹52,000
- Monthly expenses: ₹35,800
- Investments: ₹1,53,200
- Financial health score: 82
- Savings rate: 31%
- Emergency fund progress: 67%

These values are fictional and should be replaced with real user data before production use.

## Important Limitations

This is a frontend prototype and does not currently include:

- User authentication
- Database integration
- Bank account connectivity
- Payment processing
- Real-time exchange rates
- Secure financial data storage
- Budget creation forms
- Editable transactions
- Persistent user preferences
- Backend APIs
- Financial advice or investment recommendations

The application should not be used to make actual financial decisions in its current form.

## Recommended Production Enhancements

For a production-ready version, consider adding:

### Backend and data

- User authentication
- Secure database storage
- REST or GraphQL APIs
- User-specific dashboard data
- Transaction import functionality
- Recurring payment management

### Financial integrations

- Open banking or account aggregation
- UPI transaction imports
- Bank statement upload
- Automatic transaction categorisation
- Live currency exchange rates

### Security

- Encryption at rest and in transit
- Secure session management
- Multi-factor authentication
- Input validation
- Rate limiting
- Audit logs
- Privacy and consent controls

### Product improvements

- Add and edit transactions
- Create custom budgets
- Set recurring savings goals
- Configure bill reminders
- Export reports as CSV or PDF
- Add dark mode
- Add multilingual support
- Add Indian regional language options
- Add notification preferences

### Analytics improvements

- Monthly and yearly reports
- Net-worth trend tracking
- Cash-flow forecasting
- Subscription detection
- Spending anomaly alerts
- Goal completion forecasts
- Category-level budget recommendations

## Accessibility Considerations

The prototype includes:

- Semantic HTML sections
- Accessible labels for key controls
- Keyboard-friendly native form controls
- Responsive design
- Reduced-motion support
- Clear visual status indicators

Future improvements should include:

- Full keyboard navigation testing
- Screen-reader testing
- Improved focus indicators
- More robust colour contrast validation
- ARIA states for dynamic controls
- Accessible chart alternatives in tabular format

## Data and Privacy

Arth is intended to become a privacy-conscious personal finance tool.

A production implementation should clearly explain:

- What financial data is collected
- Why data is collected
- Where it is stored
- How long it is retained
- Which third parties can access it
- How users can export or delete their data

No real banking credentials or sensitive financial information should be placed in this prototype.

## Contributing

Contributions are welcome.

### Contribution workflow

1. Fork the repository.
2. Create a feature branch.

```bash
git checkout -b feature/your-feature-name
```

3. Make your changes.
4. Test the interface across desktop and mobile screen sizes.
5. Commit your changes.

```bash
git commit -m "Add your feature description"
```

6. Push the branch.

```bash
git push origin feature/your-feature-name
```

7. Open a pull request.

## Suggested Contribution Areas

- Add dark mode
- Improve accessibility
- Add real-time exchange rates
- Create a React or Next.js version
- Add local storage support
- Add transaction filtering
- Add budget editing
- Add multilingual support
- Improve chart responsiveness
- Add automated testing

## Licence

This project is available under the MIT Licence.

You may use, modify, and distribute the project according to the terms of the licence.

## Disclaimer

Arth is a portfolio and product-design prototype.

The financial figures, exchange rates, insights, transactions, bills, and investment values shown in the interface are sample data. They are not real financial records, investment advice, banking information, or guaranteed financial recommendations.

## Project Vision

Arth aims to make personal finance easier to understand for everyday users.

Instead of overwhelming users with complicated financial terminology, the dashboard focuses on clear summaries, useful patterns, and practical next steps.

The long-term vision is to create an accessible financial companion for Indian users that supports better awareness, planning, and financial confidence.
