# ExpenseTracker Frontend

React 19 SPA with Vite, providing a modern dashboard for the ExpenseTracker application.

## Tech Stack

- **React 19** with functional components & hooks
- **Vite 8** for fast builds and HMR
- **React Router v7** for client-side routing
- **Chart.js** + react-chartjs-2 for data visualization
- **Lucide React** for icons
- **Vanilla CSS** with modern design patterns

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Configure environment
cp .env.example .env
# Edit .env if your backend runs on a different URL

# 3. Start dev server
npm run dev
```

Opens at `http://localhost:5173`.

## Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start development server with HMR |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint |

## Project Structure

```
src/
├── api/
│   └── api.js              # API client (env-based URL)
├── assets/                  # Static assets
├── components/
│   ├── Layout.jsx           # Page layout wrapper
│   ├── Sidebar.jsx          # Navigation sidebar
│   └── Sidebar.css
├── context/
│   └── AuthContext.jsx      # Auth state management
├── pages/
│   ├── Dashboard.jsx        # Main dashboard with charts
│   ├── Analytics.jsx        # Spending analytics
│   ├── Budget.jsx           # Budget overview
│   ├── SetBudget.jsx        # Budget configuration
│   ├── Savings.jsx          # Savings goals
│   ├── Export.jsx            # CSV/PDF export
│   ├── Forum.jsx            # Community forum
│   ├── Profile.jsx          # User profile
│   ├── Login.jsx            # Login page
│   ├── Register.jsx         # Registration page
│   ├── ForgotPassword.jsx   # Password reset request
│   └── ResetPassword.jsx    # Password reset form
├── App.jsx                  # Router configuration
├── main.jsx                 # Entry point
└── index.css                # Global styles
```

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_URL` | Backend API URL (no trailing slash) | `http://localhost:8080` |

## Deployment (Vercel)

1. Import the GitHub repo on [vercel.com](https://vercel.com)
2. Set **Root Directory** → `frontend-react`
3. Set **Framework Preset** → `Vite`
4. Add env variable: `VITE_API_URL` → your backend URL
5. Deploy!

The `vercel.json` handles SPA routing and asset caching automatically.
