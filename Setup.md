# 🛠️ Setup & Installation

## 📌 Prerequisites
Ensure you have the following installed:
- [[Node.js](https://nodejs.org/)](https://nodejs.org/)
- [[Git](https://git-scm.com/)](https://git-scm.com/)
- A package manager (**npm** or **yarn**)

## 🔧 Clone the Repository
```bash
git clone https://github.com/yourusername/mythic-codex.git
cd mythic-codex
```

## 📦 Install Dependencies
```bash
npm install
# or
yarn install
```

## 🚀 Run the Development Server
```bash
npm run dev
```

## 🏗️ Build for Production
```bash
npm run build
npm start
```

## ⚙️ Environment Variables Setup
Create a `.env.local` file in the root directory and configure:
```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```
Ensure you replace `your_supabase_url` and `your_supabase_anon_key` with actual values from your [[Supabase Dashboard](https://app.supabase.io/)](https://app.supabase.io/).

## 🛠️ Database Setup (If using local PostgreSQL)
If running PostgreSQL locally, set up the database:
```bash
createdb mythic_codex
```
And apply migrations (if applicable).

## ✅ Verifying Installation
Once the server is running, open your browser and go to:
```
http://localhost:3000
```
You should see the Mythic Codex application running!

---

## 💡 Troubleshooting
- If `npm install` fails, ensure you have the correct **Node.js version**.
- If Supabase connection fails, double-check `.env.local` values.
- For additional support, open an issue on [[GitHub Issues](https://github.com/yourusername/mythic-codex/issues)](https://github.com/yourusername/mythic-codex/issues).