<h1 align="center">
  💰 ExpenseTracker
  <br/>
  <sub>AI-Driven Expense Tracker – Java Full Stack</sub>
</h1>

<p align="center">
  <strong>Track spending, manage budgets, set savings goals, and get AI-powered financial suggestions — all in one beautiful dashboard.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Spring_Boot-3.2.5-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React"/>
  <img src="https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL"/>
  <img src="https://img.shields.io/badge/JWT-Auth-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white" alt="JWT"/>
  <img src="https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/Chart.js-4-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Chart.js"/>
</p>

<p align="center">
  <a href="#-features">Features</a> •
  <a href="#-tech-stack">Tech Stack</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-deployment">Deployment</a> •
  <a href="#-api-reference">API Reference</a> •
  <a href="#-contributing">Contributing</a>
</p>

<p align="center">
  <a href="https://frontend-react-two-theta.vercel.app">
    <img src="https://img.shields.io/badge/🌐_Live_Demo-Visit_App-00C853?style=for-the-badge" alt="Live Demo"/>
  </a>
  &nbsp;
  <a href="https://ai-driven-expense-tracker-production.up.railway.app">
    <img src="https://img.shields.io/badge/⚙️_Backend_API-Railway-7B2FF7?style=for-the-badge" alt="Backend API"/>
  </a>
</p>

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📊 **Interactive Dashboard** | Real-time overview of income, expenses, and net balance with charts |
| 📈 **Analytics** | Category-wise breakdown, monthly trends, income vs expense comparison |
| 💳 **Transaction Management** | Add, edit, delete transactions with category tagging |
| 🎯 **Budget Tracking** | Set monthly budgets per category and track spending against limits |
| 💰 **Savings Goals** | Create savings goals, add money, and track progress |
| 🤖 **AI Suggestions** | Smart financial tips based on your spending patterns |
| 📄 **Export** | Download transaction reports as CSV or PDF |
| 💬 **Community Forum** | Share tips, ask questions, and engage with other users |
| 👤 **User Profiles** | Manage account settings and preferences |
| 🔐 **Secure Auth** | JWT-based authentication with password reset via email |

---

## 🛠 Tech Stack

### Backend
- **Framework**: Spring Boot 3.2.5 (Java 17)
- **Database**: MySQL 8.0 with JPA/Hibernate
- **Security**: Spring Security + JWT (jjwt 0.12.5)
- **PDF Export**: OpenPDF 2.0.2
- **Email**: Spring Boot Mail Starter
- **Build**: Maven

### Frontend
- **Library**: React 19 with Vite 8
- **Routing**: React Router v7
- **Charts**: Chart.js + react-chartjs-2
- **Icons**: Lucide React
- **Styling**: Vanilla CSS with modern design

---

## 🏗 Architecture

```mermaid
graph TB
    subgraph Frontend["Frontend (Vercel)"]
        A[React 19 + Vite] --> B[React Router]
        A --> C[Chart.js]
        A --> D[Auth Context]
    end

    subgraph Backend["Backend (Railway)"]
        E[Spring Boot 3.2] --> F[REST Controllers]
        F --> G[Service Layer]
        G --> H[JPA Repositories]
        E --> I[Spring Security]
        I --> J[JWT Auth Filter]
    end

    subgraph Database["Database (Railway MySQL)"]
        K[(MySQL 8.0)]
    end

    A -->|HTTPS API Calls| F
    H --> K
    J -->|Validate Token| D
```

---

## 🚀 Getting Started

### Prerequisites

- **Java 17+** — [Download](https://adoptium.net/)
- **Maven 3.8+** — [Download](https://maven.apache.org/download.cgi)
- **Node.js 20+** — [Download](https://nodejs.org/)
- **MySQL 8.0+** — [Download](https://dev.mysql.com/downloads/)

### 1. Clone the Repository

```bash
git clone https://github.com/Mohankumar-K1006/AI-driven-expense-tracker.git
cd AI-driven-expense-tracker
```

### 2. Backend Setup

```bash
cd backend

# Configure environment (copy and edit .env.example)
cp .env.example .env
# Edit .env with your database credentials

# Run the Spring Boot server
mvn spring-boot:run
```

The backend will start at `http://localhost:8080`.

### 3. Frontend Setup

```bash
cd frontend-react

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Edit .env if your backend runs on a different port

# Start the dev server
npm run dev
```

The frontend will start at `http://localhost:5173`.

### Environment Variables

#### Backend (`backend/.env`)

| Variable | Description | Default |
|----------|-------------|---------|
| `DB_URL` | MySQL JDBC URL | `jdbc:mysql://localhost:3306/expensedb` |
| `DB_USERNAME` | Database username | `root` |
| `DB_PASSWORD` | Database password | `yourpassword` |
| `JWT_SECRET` | JWT signing secret (min 256-bit) | — |
| `JWT_EXPIRATION` | Token expiry in ms | `86400000` (24h) |
| `CORS_ALLOWED_ORIGINS` | Comma-separated allowed origins | `http://localhost:5173` |
| `MAIL_HOST` | SMTP host | `smtp.gmail.com` |
| `MAIL_PORT` | SMTP port | `587` |
| `MAIL_USERNAME` | SMTP username | — |
| `MAIL_PASSWORD` | SMTP app password | — |
| `PORT` | Server port | `8080` |

#### Frontend (`frontend-react/.env`)

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_URL` | Backend API URL (no trailing slash) | `http://localhost:8080` |

---

## 🌐 Deployment

### Backend → Railway

1. **Create a Railway account** at [railway.app](https://railway.app)
2. **New Project** → **Deploy from GitHub Repo** → Select this repository
3. **Add MySQL** → Click **"+ New"** → **Database** → **MySQL**
4. **Set environment variables** in the Railway dashboard:
   - `DB_URL` → Use Railway's MySQL connection string: `jdbc:mysql://${{MySQL.MYSQLHOST}}:${{MySQL.MYSQLPORT}}/${{MySQL.MYSQLDATABASE}}`
   - `DB_USERNAME` → `${{MySQL.MYSQLUSER}}`
   - `DB_PASSWORD` → `${{MySQL.MYSQLPASSWORD}}`
   - `JWT_SECRET` → Generate a strong secret (e.g., `openssl rand -base64 64`)
   - `CORS_ALLOWED_ORIGINS` → Your Vercel frontend URL (e.g., `https://expense-tracker-xxx.vercel.app`)
   - `SPRING_PROFILES_ACTIVE` → `prod`
5. **Set root directory** → `backend`
6. **Deploy** — Railway auto-detects the Dockerfile and builds

### Frontend → Vercel

1. **Create a Vercel account** at [vercel.com](https://vercel.com)
2. **New Project** → **Import Git Repository** → Select this repository
3. **Configure**:
   - **Root Directory** → `frontend-react`
   - **Framework Preset** → `Vite`
   - **Build Command** → `npm run build`
   - **Output Directory** → `dist`
4. **Set environment variable**:
   - `VITE_API_URL` → Your Railway backend URL (e.g., `https://expense-tracker-production-xxx.up.railway.app`)
5. **Deploy**

### Post-Deployment Checklist

- [ ] Backend health: `curl https://your-railway-url/api/auth/login` returns a response
- [ ] Frontend loads at Vercel URL
- [ ] Register a new account → Login → Add a transaction
- [ ] Verify all features: Dashboard, Analytics, Budget, Savings, Export, Forum

---

## 📡 API Reference

### Authentication
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/register` | Register a new user |
| `POST` | `/api/auth/login` | Login and receive JWT token |
| `POST` | `/api/auth/forgot-password` | Request password reset email |
| `POST` | `/api/auth/reset-password/{token}` | Reset password with token |

### Transactions
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/transactions/all` | Get all user transactions |
| `POST` | `/api/transactions/add` | Add a new transaction |
| `PUT` | `/api/transactions/{id}` | Update a transaction |
| `DELETE` | `/api/transactions/{id}` | Delete a transaction |
| `GET` | `/api/transactions/summary` | Get transaction summary |

### Analytics
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/analytics/summary` | Financial summary |
| `GET` | `/api/analytics/category` | Category-wise breakdown |
| `GET` | `/api/analytics/monthly` | Monthly trends |
| `GET` | `/api/analytics/income-vs-expense` | Income vs expense data |

### Budget
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/budget/set` | Set monthly budget |
| `GET` | `/api/budget/analysis` | Budget analysis |

### Savings
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/savings/all` | Get all savings goals |
| `POST` | `/api/savings/add` | Create a savings goal |
| `POST` | `/api/savings/{id}/add-money` | Add money to a goal |
| `DELETE` | `/api/savings/{id}` | Delete a savings goal |

### Forum
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/forum/posts` | Get all forum posts |
| `GET` | `/api/forum/communities` | Get communities |
| `POST` | `/api/forum/posts` | Create a post |
| `POST` | `/api/forum/posts/{id}/like` | Toggle like on a post |
| `POST` | `/api/forum/posts/{id}/comment` | Add a comment |

### Profile
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/profile` | Get user profile |
| `PUT` | `/api/profile` | Update profile |

### Export
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/export/csv` | Download transactions as CSV |
| `GET` | `/api/export/pdf` | Download transactions as PDF |

### Suggestions
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/suggestions` | Get AI-powered suggestions |

> **Note:** All endpoints except `/api/auth/**` require a JWT token in the `Authorization` header.

---

## 📁 Project Structure

```
AI-driven-expense-tracker/
├── backend/                          # Spring Boot API
│   ├── src/main/java/com/expensetracker/
│   │   ├── config/                   # CORS & Security config
│   │   ├── controller/               # REST controllers
│   │   ├── dto/                      # Request/Response DTOs
│   │   ├── model/                    # JPA entities
│   │   ├── repository/               # Data repositories
│   │   ├── security/                 # JWT filter & utilities
│   │   └── service/                  # Business logic
│   ├── Dockerfile                    # Production Docker build
│   └── pom.xml                       # Maven dependencies
│
├── frontend-react/                   # React SPA
│   ├── src/
│   │   ├── api/                      # API client
│   │   ├── components/               # Shared components
│   │   ├── context/                  # Auth context
│   │   ├── pages/                    # Page components
│   │   ├── App.jsx                   # Router setup
│   │   └── main.jsx                  # Entry point
│   ├── vercel.json                   # Vercel deployment config
│   └── package.json                  # Node dependencies
│
├── .github/workflows/                # CI/CD pipelines
├── LICENSE                           # MIT License
├── CONTRIBUTING.md                   # Contribution guide
└── README.md                         # This file
```

---

## 🤝 Contributing

Contributions are welcome! Please read the [Contributing Guide](CONTRIBUTING.md) for details on the process.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Built with ❤️ by <strong>Mohankumar</strong>
</p>
