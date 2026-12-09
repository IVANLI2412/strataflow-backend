# Contributing to StrataFlow Backend

We welcome contributions to the **StrataFlow Backend**! This repository powers the off-chain indexing engine, SEP-10 authentication service, and webhook dispatcher for the StrataFlow protocol on Stellar.

---

## 🛠️ Development Setup

### 1. Prerequisites
- **Node.js**: v22.12+ (required by `@stellar/stellar-sdk` 17)
- **npm**: v10.x+
- **PostgreSQL**: v16 (optional; the repository automatically operates with in-memory persistence if no database is connected)

### 2. Local Setup
```bash
# Clone the repository
git clone https://github.com/StrataFlow-Org/strataflow-backend.git
cd strataflow-backend

# Install dependencies
npm install

# Copy environment template
cp .env.example .env

# Start development server with file watching
npm run dev
```

---

## 🧪 Testing & Verification

All contributions must satisfy automated verification before merge:

```bash
# Run unit and integration tests (163 tests)
npm test

# Run TypeScript type check
npm run lint

# Compile production build
npm run build
```

---

## 🌿 Contribution Workflow

1. Create a feature branch:
   ```bash
   git checkout -b feat/your-improvement
   ```
2. Adhere to Conventional Commits:
   - `feat(scope): ...`
   - `fix(scope): ...`
   - `test(scope): ...`
   - `docs(scope): ...`
3. Verify that zero secret keys or private seeds are exposed in test assertions or fixtures.
4. Submit your pull request with complete reproduction steps.

---

## 🌊 Contributing through the Stellar Wave

StrataFlow takes part in the [Drips Stellar Wave](https://www.drips.network/wave). Issues eligible for Wave points carry the [`Stellar Wave`](https://github.com/StrataFlow-Org/strataflow-backend/issues?q=is%3Aissue+is%3Aopen+label%3A%22Stellar+Wave%22) label, plus a `complexity:` label (trivial / medium / high) that matches the points in the Wave app.

1. Pick an unassigned `Stellar Wave` issue and comment to request assignment. Please hold one Wave issue at a time.
2. Read the issue's acceptance criteria; ask questions on the issue before you start coding, not in the PR.
3. Open a PR that references the issue (`Closes #N`), and include test output. For UI work, include a screenshot or short recording.
4. AI-assisted code is fine, but you must have run it and be able to explain it. Untested or unreviewed generated PRs will be closed.

The cross-repo plan lives in [ROADMAP.md](https://github.com/StrataFlow-Org/strataflow-web/blob/main/ROADMAP.md).

---

## 📜 Code of Conduct

All contributors must abide by our [Code of Conduct](CODE_OF_CONDUCT.md).
