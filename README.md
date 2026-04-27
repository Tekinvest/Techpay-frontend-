# Techpay Frontend

React dashboard for **Techpay** — Programmable Payments Infrastructure for Africa on Stellar.

Covers: payment routing UI, subscription management, transaction history, and real-time updates.

---

## Stack

| Tool | Version |
|---|---|
| React | 18 |
| TypeScript | 5 |
| Vite | 5 |
| Tailwind CSS | 3 |
| Zustand | 4 |
| Recharts | 2 |
| React Router | 6 |

---

## Folder Structure

```
src/
├── pages/
│   ├── PaymentPage.tsx        # Asset select + amount input + route fetch
│   ├── RoutesPage.tsx         # Route results + fee breakdown + confirm
│   ├── SubscriptionPage.tsx   # Active plans + subscribe/cancel
│   ├── HistoryPage.tsx        # Paginated transaction history
│   └── DashboardPage.tsx      # Overview stats
│
├── components/
│   ├── payment/
│   │   ├── PaymentForm.tsx        # Main payment input form
│   │   ├── AssetSelector.tsx      # Searchable asset dropdown
│   │   ├── AmountInput.tsx        # Numeric input with 7dp validation
│   │   ├── RouteList.tsx          # Ranked route cards
│   │   ├── RouteCard.tsx          # Single route: amount, fee, hops
│   │   ├── FeeBreakdown.tsx       # Per-hop fee detail
│   │   └── ConfirmationModal.tsx  # Review + confirm before submit
│   │
│   ├── subscription/
│   │   ├── PlanList.tsx           # Grid of available plans
│   │   ├── PlanCard.tsx           # Plan: name, price, interval
│   │   ├── SubscribeButton.tsx    # Subscribe / cancel action
│   │   └── BillingStatus.tsx      # ACTIVE / PAST_DUE / CANCELLED badge
│   │
│   ├── history/
│   │   ├── TransactionTable.tsx   # Sortable paginated table
│   │   └── TransactionFilters.tsx # Date, asset, status filters
│   │
│   └── shared/
│       ├── Layout.tsx             # App shell with sidebar/navbar
│       ├── Navbar.tsx             # Top navigation
│       ├── LoadingSpinner.tsx     # Skeleton + spinner
│       └── ErrorMessage.tsx       # User-friendly error display
│
├── hooks/
│   ├── useRoutes.ts           # Fetch + cache route results
│   ├── useSubscriptions.ts    # Subscription CRUD
│   ├── useTransactions.ts     # Transaction history queries
│   └── useWebSocket.ts        # Live status updates via WS
│
├── api/
│   ├── client.ts              # Axios instance with base URL + auth header
│   ├── payments.ts            # getRoutes(), submitTransaction()
│   ├── subscriptions.ts       # getPlans(), subscribe(), cancel()
│   └── history.ts             # getHistory(), exportCsv()
│
├── store/
│   ├── paymentStore.ts        # Zustand: selected route, tx status
│   └── subscriptionStore.ts   # Zustand: active subscriptions
│
├── types/index.ts             # Shared TypeScript types
└── utils/
    ├── format.ts              # Currency, date, address formatting
    └── validation.ts          # Amount, asset validation helpers
```

---

## Quick Start

```bash
cp .env.example .env
npm install
npm run dev
```

App runs at `http://localhost:5173`.

---

## Scripts

```bash
npm run dev       # Start dev server
npm run build     # Production build
npm run lint      # ESLint
npm run test      # Vitest unit tests
npm run test:e2e  # Playwright E2E tests
```

---

## Environment Variables

| Variable | Description |
|---|---|
| `VITE_API_BASE_URL` | Backend API base URL |
| `VITE_WS_URL` | WebSocket URL for live updates |
| `VITE_STELLAR_NETWORK` | `testnet` or `mainnet` |

---

## License

MIT
