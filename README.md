# School Fees Management System

**Automated school fees tracking with M-Pesa integration**

This is a full-stack web application that automates school fees collection and tracking using **M-Pesa STK Push** payments. Parents can pay via M-Pesa, and the system automatically updates student balances without manual intervention.

---

## 🚀 Features

### For School Admins
- **📊 Real-time Dashboard**: View total collections, outstanding balances, and payment status at a glance
- **👨‍🎓 Student Management**: Track all students with their grades, parent contacts, and fee balances
- **💳 Payment Initiation**: Trigger M-Pesa STK Push directly to parent's phone from the admin portal
- **📜 Payment History**: Complete audit trail of all transactions with M-Pesa codes
- **💰 Fee Structures**: Define fees per grade and term
- **🔔 Automated Updates**: Payments are confirmed automatically via M-Pesa callback — no SMS checking needed!

### For Parents
- **🔍 Balance Lookup**: Check child's fees balance using admission number (no login required)
- **💸 Self-Service Payment**: Initiate M-Pesa payment directly from the parent portal
- **📱 M-Pesa Integration**: Receive payment prompt on phone, enter PIN, done!
- **🧾 Receipt History**: View all past payments with M-Pesa codes

---

## 🛠️ Tech Stack

### Backend
- **Django 5.2.4** — Python web framework
- **Django REST Framework** — API endpoints
- **SQLite** (dev) / **PostgreSQL** (production) — Database
- **Safaricom Daraja API** — M-Pesa STK Push integration
- **JWT Authentication** — Token-based auth for admin

### Frontend
- **React 18 + TypeScript** — UI framework
- **Vite** — Build tool
- **TailwindCSS** — Styling
- **React Query** — Data fetching and caching
- **React Router** — Navigation
- **Axios** — HTTP client

---

## 📦 Installation & Setup

### Prerequisites
- **Python 3.8+**
- **Node.js 18+**
- **M-Pesa Sandbox Credentials** (get from [Safaricom Daraja Portal](https://developer.safaricom.co.ke/))

### Backend Setup

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd school_fees
```

2. **Create virtual environment**
```bash
python -m venv .venv
.venv\Scripts\activate  # Windows
source .venv/bin/activate  # Mac/Linux
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

4. **Configure environment variables**
Create `.env` file in the project root:
```env
SECRET_KEY=your_secret_key
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

MPESA_CONSUMER_KEY=your_key
MPESA_CONSUMER_SECRET=your_secret
MPESA_SHORTCODE=174379
MPESA_PASSKEY=bfb279f9aa9bdbcf158e97dd71a467cd2e0c893059b10f78e6b72ada1ed2c919
MPESA_CALLBACK_URL=https://your-ngrok-url.ngrok.io/api/payments/callback/
MPESA_ENVIRONMENT=sandbox
```

5. **Run migrations**
```bash
python manage.py migrate
```

6. **Create superuser**
```bash
python manage.py createsuperuser
```
Or use default: `admin` / `admin1234`

7. **Start the server**
```bash
python manage.py runserver
```
Backend runs at: http://localhost:8000

### Frontend Setup

1. **Navigate to frontend folder**
```bash
cd school_fees_frontend
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure environment**
Create `.env` file:
```env
VITE_API_BASE_URL=http://localhost:8000/api
```

4. **Start dev server**
```bash
npm run dev
```
Frontend runs at: http://localhost:5173

---

## 🧪 Testing

### 1. Access the Admin Portal
- Navigate to http://localhost:5173/login
- Login with: `admin` / `admin1234`

### 2. Set Up Test Data
1. Create a **Grade** (e.g., "Grade 1")
2. Create a **Fee Structure** (e.g., Term 1, 2026, KES 50,000)
3. Create a **Student** with parent's M-Pesa phone number (254XXXXXXXXX format)

### 3. Test M-Pesa Payment
1. Click on the student → "Initiate Payment"
2. Enter amount and phone number
3. Click "Send STK Push"
4. Check your phone for M-Pesa prompt (sandbox uses test numbers)
5. Enter PIN
6. Payment auto-confirms in the system via callback!

### 4. Test Parent Portal
- Navigate to http://localhost:5173
- Enter student's admission number
- View balance and payment history
- Test self-service payment

---

## 📱 M-Pesa Integration

### How It Works

```
1. Admin/Parent triggers payment
      ↓
2. Django calls Daraja API (STK Push)
      ↓
3. Parent receives M-Pesa prompt on phone
      ↓
4. Parent enters PIN to confirm
      ↓
5. Safaricom calls Django callback URL automatically
      ↓
6. Django updates Payment record with M-Pesa code
      ↓
7. Student balance updates instantly — NO MANUAL WORK!
```

### Setting Up Ngrok (for local testing)

M-Pesa callbacks need a public URL. Use ngrok during development:

```bash
# Install ngrok from https://ngrok.com
ngrok http 8000
```

Copy the HTTPS URL (e.g., `https://abc123.ngrok.io`) and update:
- `.env`: `MPESA_CALLBACK_URL=https://abc123.ngrok.io/api/payments/callback/`
- Register this URL in [Daraja Portal](https://developer.safaricom.co.ke/)

---

## 🚀 Deployment

See [DEPLOYMENT.md](DEPLOYMENT.md) for full production deployment guide.

**Quick Deploy Options:**
- **Backend**: Railway, Render, Heroku, DigitalOcean
- **Frontend**: Vercel, Netlify
- **Database**: Switch to PostgreSQL for production

**⚠️ Production Checklist:**
- Set `DEBUG=False`
- Use PostgreSQL
- Register production callback URL with Safaricom
- Enable HTTPS
- Change default admin password

---

## 📁 Project Structure

```
school_fees/
├── manage.py
├── db.sqlite3
├── requirements.txt
├── .env
├── school_fees/              # Django project config
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── payments/                 # Main Django app
│   ├── models.py             # Grade, Student, FeeStructure, Payment
│   ├── views.py              # API endpoints + M-Pesa handlers
│   ├── serializers.py        # DRF serializers
│   ├── mpesa_service.py      # M-Pesa Daraja API helper
│   ├── admin.py              # Django admin registration
│   └── urls.py               # API routes
└── school_fees_frontend/     # React app
    ├── src/
    │   ├── api/              # API client + types
    │   ├── components/       # Reusable components
    │   ├── contexts/         # Auth context
    │   ├── pages/            # Page components
    │   ├── App.tsx           # Main app with routing
    │   └── main.tsx          # Entry point
    ├── package.json
    ├── tailwind.config.js
    └── vite.config.ts
```

---

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/login/` — Get JWT tokens
- `POST /api/auth/refresh/` — Refresh access token

### Admin Endpoints (require auth)
- `GET /api/dashboard/` — Dashboard statistics
- `GET /api/students/` — List all students
- `GET /api/students/{id}/` — Student details
- `GET /api/students/{id}/payments/` — Student payment history
- `POST /api/payments/stk-push/` — Initiate M-Pesa payment
- `GET /api/payments/` — List all payments
- `GET /api/fee-structures/` — List fee structures
- `GET /api/grades/` — List grades

### Parent Portal (public, no auth)
- `GET /api/parent/balance/?admission_number=ABC123` — Check balance
- `GET /api/parent/payments/?admission_number=ABC123` — Payment history
- `POST /api/parent/pay/` — Self-service payment initiation

### M-Pesa Callback (public, no auth)
- `POST /api/payments/callback/` — Safaricom calls this automatically

---

## 🎯 Problem Solved

**Before:**
1. Parent pays school fees via M-Pesa
2. Parent forgets to notify school
3. School admin must manually:
   - Check SMS messages one by one
   - Match M-Pesa codes to students
   - Update spreadsheets
   - Notify parent if payment not found
4. Time-consuming, error-prone, frustrating 😤

**After (with this system):**
1. Parent pays via M-Pesa (triggered from portal or manually)
2. System **automatically** receives callback from Safaricom
3. Student balance updates **instantly**
4. Admin sees real-time dashboard
5. Zero manual work! ✅

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first.

---

## 📄 License

MIT License

---

## 👨‍💻 Author

Built with ❤️ by [Your Name]

---

## 📞 Support

For M-Pesa integration help, refer to:
- [Safaricom Daraja Documentation](https://developer.safaricom.co.ke/Documentation)
- [Daraja API Sandbox](https://developer.safaricom.co.ke/test_credentials)

For issues, open a GitHub issue or contact [your-email@example.com]
#   F e e _ m a n a g e m e n t _ s y s t e m  
 