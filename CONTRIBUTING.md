# Contributing to ExpenseTracker

Thank you for your interest in contributing to **ExpenseTracker**! 🎉

## How to Contribute

### 1. Fork & Clone

```bash
git clone https://github.com/<your-username>/AI-driven-expense-tracker.git
cd AI-driven-expense-tracker
```

### 2. Create a Branch

```bash
git checkout -b feature/your-feature-name
```

### 3. Make Your Changes

- Follow existing code style and conventions
- Write clear, descriptive commit messages
- Add comments for complex logic

### 4. Test Your Changes

**Frontend:**
```bash
cd frontend-react
npm install
npm run build    # Ensure no build errors
npm run lint     # Ensure no lint errors
```

**Backend:**
```bash
cd backend
mvn clean package -DskipTests   # Ensure compilation succeeds
mvn test                         # Run tests
```

### 5. Submit a Pull Request

- Push your branch to your fork
- Open a PR against the `main` branch
- Describe what your changes do and why
- Reference any related issues

## Code Style

- **Java**: Follow standard Java conventions, use Lombok where appropriate
- **React**: Functional components with hooks, keep components focused
- **CSS**: Use vanilla CSS, follow existing naming conventions
- **Commits**: Use clear, descriptive messages (e.g., `feat: add budget alerts`)

## Reporting Issues

- Use GitHub Issues to report bugs or request features
- Include steps to reproduce, expected vs actual behavior
- Add screenshots for UI issues

## Code of Conduct

Be respectful, inclusive, and constructive. We're all here to learn and build.

---

Thank you for helping make ExpenseTracker better! 🚀
