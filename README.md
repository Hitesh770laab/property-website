# Puneet Dealers — Premium Plots & Land

A luxury real estate landing page for Puneet Dealers.

---

## 🚀 Deploy to Vercel

### Option 1 — Vercel CLI (fastest)

```bash
# Install Vercel CLI globally (one-time)
npm install -g vercel

# From inside this project folder:
vercel

# Follow the prompts:
#   Set up and deploy? → Y
#   Which scope? → your account
#   Link to existing project? → N
#   Project name → puneet-dealers (or any name)
#   In which directory is your code? → ./ (press Enter)
#   Want to override settings? → N
```

Your site will be live at `https://puneet-dealers.vercel.app` (or similar).

---

### Option 2 — GitHub + Vercel Dashboard (recommended for ongoing updates)

1. Push this folder to a GitHub repository:
   ```bash
   git init
   git add .
   git commit -m "Initial deploy"
   git remote add origin https://github.com/YOUR_USERNAME/puneet-dealers.git
   git push -u origin main
   ```

2. Go to [vercel.com](https://vercel.com) → **Add New Project**
3. Import the GitHub repository
4. Leave all settings as default — click **Deploy**
5. Done ✅

---

## 🔧 Local Development

```bash
npm install
npm run dev
# Open http://localhost:3000
```

---

## 📁 Project Structure

```
puneet-dealers/
├── index.html      ← The entire website (HTML + CSS + JS, self-contained)
├── vercel.json     ← Vercel deployment config & headers
├── package.json    ← Project metadata & dev server script
├── .gitignore      ← Git ignore rules
└── README.md       ← This file
```

---

## ✏️ Customisation

All content lives in `index.html`. Key things you may want to update:

| What | Where in index.html |
|------|-------------------|
| Phone number | Search `83078 18634` |
| Email address | Search `hiteshpfp@gmail.com` |
| EmailJS keys | Search `YOUR_SERVICE_ID` |
| Property listings | Search `<!-- PROPERTIES -->` section |
| Dealer photo | The `<img>` inside `#dealer-badge` |

---

*Built with vanilla HTML, CSS & Three.js — zero build tools required.*
