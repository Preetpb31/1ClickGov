# OneClickGov AI Platform

OneClickGov is an AI-powered, E2EE sandboxed form-filling platform designed to automate and simplify government job and examination applications in India (UPSC, SSC, RRB, etc.). It helps candidates store their profiles securely, resize and compress document uploads automatically, and auto-fill complex official portals without security leaks.

## 🚀 Key Features

1. **AI Auto-Fill Simulator**: Sandboxed government portal simulation showing real-time form auto-fill matching, credential mapping, and CAPTCHA validation.
2. **Document Vault & Resizer**: Local document compression and resizing widgets optimized for SSC and UPSC portal dimensions (e.g., photo 200x230px, signature 140x60px).
3. **DigiLocker Integration**: Mock DigiLocker 2FA synchronization that automatically pulls and verifies credentials (using test PIN `123456`).
4. **PostgreSQL Backend**: Seamless synchronization of candidate profile details, document uploads, tracking submissions, and secure audit access logs.
5. **Real-time Audit Logs**: Local and server-side tracking of administrative data access events to guarantee full transparency.
6. **Dynamic Theme Engine**: Premium responsive layouts supporting Dark/Light settings and color personalization options.

---

## 📁 File Structure

```text
oneclickgov-platform/
│
├── index.html                  # Core application shell & header, footer overlays
├── robots.txt                  # Search engine crawl rules (SEO)
├── sitemap.xml                 # Search engine indexing mapping (SEO)
├── README.md                   # This documentation guide
├── package.json                # Root package configuration (Vite, concurrently)
├── vite.config.js              # Vite config with /api proxy setup
│
├── src/                        # Frontend assets & scripts
│   ├── css/
│   │   └── style.css           # Premium theme variable system, animations, & layouts
│   ├── data/
│   │   └── jobs.js             # Local mock job registry & sample candidate profile
│   ├── components/
│   │   └── pages.js            # HTML templates for views (Dashboard, Jobs, Vault, etc.)
│   └── main.js                 # Router, state synchronizers, & form handlers
│
└── backend/                    # Node.js + Express API server
    ├── server.js               # Express API endpoints & memory fallbacks
    ├── db.js                   # PostgreSQL database pool configuration
    ├── schema.sql              # Relational SQL schema definitions
    └── package.json            # Backend package scripts & dependencies
```

---

## ⚙️ Quick Start

### 1. Database Setup (PostgreSQL)
Ensure you have a PostgreSQL database running. Import the database schema:
```bash
psql -U postgres -d oneclickgov -f backend/schema.sql
```

### 2. Configure Environment Variables
Create a `.env` file in the `backend/` directory:
```env
PGHOST=localhost
PGPORT=5432
PGDATABASE=oneclickgov
PGUSER=postgres
PGPASSWORD=your_password
```

### 3. Run the Platform
To launch both the Vite frontend server and Express backend server concurrently, run the following command in the root folder:
```bash
npm install
cd backend && npm install && cd ..
npm start
```
* Frontend runs on: `http://localhost:3000`
* Backend runs on: `http://localhost:5000`
