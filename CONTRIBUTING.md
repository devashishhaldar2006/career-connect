# Contributing to Career Connect

Thank you for your interest in contributing to **Career Connect**! We welcome bug fixes, feature requests, documentation improvements, and architectural enhancements.

---

## 📋 Code of Conduct

By participating in this project, you agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md). Please report any unacceptable behavior to [workfordevashishhaldar@gmail.com](mailto:workfordevashishhaldar@gmail.com).

---

## 🛠 Local Development Setup

### 1. Prerequisites
- **Node.js**: `v18.x` or higher
- **npm**: `v9.x` or higher
- **Git**
- Accounts & API keys for:
  - **Clerk** (Authentication)
  - **Stream.io** (Audio / Video / Chat)
  - **MongoDB Atlas** (Database)
  - **Inngest** (Event orchestration)

### 2. Clone the Repository
```bash
git clone https://github.com/devashishhaldar2006/career-connect.git
cd career-connect
```

### 3. Install Dependencies
```bash
# Install root, backend, and frontend dependencies
npm run build
```
Or individually:
```bash
cd backend && npm install
cd ../frontend && npm install
```

### 4. Configure Environment Variables
- Create `.env` inside `backend/`:
  ```env
  PORT=5000
  NODE_ENV=development
  MONGO_URI=your_mongodb_connection_string
  CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
  CLERK_SECRET_KEY=your_clerk_secret_key
  STREAM_API_KEY=your_stream_api_key
  STREAM_API_SECRET=your_stream_api_secret
  INNGEST_SIGNING_KEY=your_inngest_signing_key
  FRONTEND_URL=http://localhost:5173
  ```
- Create `.env` inside `frontend/`:
  ```env
  VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
  VITE_API_URL=http://localhost:5000/api
  VITE_STREAM_API_KEY=your_stream_api_key
  ```

### 5. Run the Application
In separate terminal sessions:
```bash
# Terminal 1: Backend
npm run dev --prefix backend

# Terminal 2: Frontend
npm run dev --prefix frontend
```

---

## 🌿 Branching & Workflow

1. **Fork & Branch**:
   - Create a branch with a descriptive name from `main`:
     ```bash
     git checkout -b feat/your-feature-name
     # or
     git checkout -b fix/issue-description
     ```

2. **Commit Conventions**:
   Follow conventional commits:
   - `feat:` New feature
   - `fix:` Bug fix
   - `docs:` Documentation updates
   - `refactor:` Code improvements without behavioral change
   - `style:` Formatting / styling changes
   - `perf:` Performance improvements

3. **Testing & Linting**:
   - Ensure the frontend builds cleanly without errors:
     ```bash
     npm run build --prefix frontend
     ```

4. **Submit a Pull Request**:
   - Open a PR against the `main` branch.
   - Provide a clear summary of changes, screenshots (if UI changes), and reference any related issues.

---

## 💡 Suggestions & Issue Reporting

- Search existing issues before creating a new one.
- When filing a bug report, include reproduction steps, environment details, and expected vs. actual behavior.
- Feature requests should detail the motivation and proposed implementation approach.

Thank you for helping make Career Connect better! 🚀

