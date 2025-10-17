# 1. Clone
git clone https://github.com/Swyamk/santosa_bhai_proj.git
cd santosa_bhai_proj

# 2. Backend
cd backend
npm install && npm start  # http://localhost:3001

# 3. Frontend (new terminal)
cd ../frontend
npm install && npm run dev  # http://localhost:3000


Use test IDs: S101, S102, S103

🔧 Configuration
📧 Email Setup (Choose One)
Service	Free Quota	Env Var Example
Resend	3,000/mo	RESEND_API_KEY=...
Gmail	500/day	EMAIL_USER=you@gmail.com
SendGrid	100/mo	SENDGRID_API_KEY=...
📱 WhatsApp Setup
Service	Cost	Env Var Example
Green API	$10/month	GREEN_API_ID_INSTANCE=...
Twilio	Pay-per-use	TWILIO_ACCOUNT_SID=...
🔥 Firebase Setup

Enable Firestore & Storage

Generate service account JSON

Add to backend .env:

FIREBASE_PROJECT_ID=...
FIREBASE_CLIENT_EMAIL=...
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n"
FIREBASE_STORAGE_BUCKET=...

📁 Structure
santosa_bhai_proj/
├── frontend/      # Next.js app
├── backend/       # Express.js server
└── seed/          # Sample student/materials

🧪 API Endpoints
POST /api/lookup
{ "id": "S101" }

POST /api/deliver
{
  "studentId": "S101",
  "materialIds": ["M001"],
  "method": "email",
  "contact": "user@example.com"
}

GET /health

🚢 Deployment
Frontend (Vercel)
cd frontend
vercel --prod

Backend (Railway/Heroku)
cd backend
# Deploy as Node.js app

✅ Security

Signed URLs (10 min expiry)

Firebase Auth & Firestore rules

Rate limiting (Express)

CORS protection

🙋 Support

📧 Email: swyamk.facts@gmail.com

🐞 Issues: GitHub Issues

📄 License

MIT — see LICENSE


---

Let me know if you want:

- A **"Vercel-only" version**  
- A **custom version for open-source showcasing**  
- Or an **even shorter landing-style README**

You can now directly replace your current `README.md` with this version. ✅


give me in a coded form so that i can directly paste in the read me file 
