# 🤝 Contributing to Mythic Codex

Thank you for considering contributing to **Mythic Codex**! We welcome all contributions, whether it's fixing bugs, adding features, or improving documentation.

---

## 🛠 How to Contribute

1. **Fork the repository** to your GitHub account.
2. **Clone your forked repo** locally:
   ```bash
   git clone https://github.com/yourusername/mythic-codex.git
   cd mythic-codex
   ```
3. **Create a new branch** for your feature or fix:
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. **Make your changes and commit them**:
   ```bash
   git add .
   git commit -m "feat: short description of your change"
   ```
5. **Push your branch to GitHub**:
   ```bash
   git push origin feature/your-feature-name
   ```
6. **Open a Pull Request to the `develop` branch**

---

## 🎯 Contribution Guidelines

### ✅ Code Style

- Follow the existing **project structure**.
- Use **meaningful commit messages** following the conventional commit format:
  - `feat: Added new character sheet layout`
  - `fix: Resolved issue with initiative tracker`
  - `refactor: Improved database schema`
- Keep code **clean and well-documented**.
- Use **TypeScript** for all new code.

### ✅ Branch Naming Convention

- Use the following branch naming format:
  - `feature/your-feature-name` → New features.
  - `fix/issue-description` → Bug fixes.
  - `chore/dependency-update` → Dependency updates.
  - `docs/documentation-change` → Documentation updates.

### ✅ Commit Message Guidelines

- Use **imperative tense** (`Add`, `Fix`, `Improve`, etc.).
- Keep messages concise but descriptive.
- Example structure:
  ```
  feat: Implemented new party management system

  - Added functionality to track party members
  - Implemented real-time updates using Supabase Realtime
  ```

---

## 🔧 Code Standards

### 📌 Variable Naming

- Use **camelCase** for variables and functions: `characterData`, `fetchPartyInfo()`.
- Use **PascalCase** for components: `CharacterSheet.tsx`.
- Use **UPPER\_CASE** for constants and define them in `constants.ts`.
- **Boolean variables/functions** should start with `is`, `has`, or `can`:
  ```ts
  const isPlayerReady = true;
  const hasInventorySpace = false;
  function canCastSpell() {
      return true;
  }
  ```

### 📌 File & Folder Structure

- Place reusable UI components in `components/`.
- Store API interaction functions in `pages/api/` (Next.js API Routes).
- Centralize static constants in `constants.ts`.
- All page components should be inside `pages/`.
- Utility functions should be placed in `utils/`.

### 📌 Next.js Specific Rules

- Use **getServerSideProps** or **getStaticProps** when needed for pre-fetching data.
- Use **App Router (****`app/`****) if migrating to Next.js 13+**.
- Keep API routes inside `pages/api/`, avoiding external Express.js setups.
- Use `next/image` for optimized images instead of `<img>`.
- Use `next/link` for navigation instead of `<a href="">`.

---

## ✅ Issues & Feature Requests

- Report bugs or suggest new features in [[GitHub Issues](https://github.com/yourusername/mythic-codex/issues)](https://github.com/yourusername/mythic-codex/issues).
- Use clear and descriptive titles.

---

## 🔧 Local Development Guidelines

- Make sure all dependencies are installed before working on any changes:
  ```bash
  npm install
  ```
- Run the project locally to test your changes:
  ```bash
  npm run dev
  ```
- If you're making API-related changes, ensure your **Supabase environment variables** are set in `.env.local`.
- Check for TypeScript errors before committing:
  ```bash
  npm run type-check
  ```

---

## 📜 License

By contributing, you agree that your code will be licensed under the [[MIT License](https://chatgpt.com/g/g-p-67b62b7b9e148191843a7857e3f9ccdf-d-d-character-builder/c/LICENSE)](LICENSE).

---

## 💬 Need Help?

If you need any help, feel free to open a discussion in [[GitHub Discussions](https://github.com/yourusername/mythic-codex/discussions)](https://github.com/yourusername/mythic-codex/discussions) or join our **Discord community** (if applicable).