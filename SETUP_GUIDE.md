# 🎫 EVENTHUB - Complete Setup & Run Guide

## 📋 SYSTEM REQUIREMENTS

Before you start, make sure you have:

| Requirement | Version | Download Link |
|------------|---------|---------------|
| Python | 3.10+ | https://www.python.org/downloads/ |
| pip | Latest | Comes with Python |
| Git (optional) | Any | https://git-scm.com/downloads |

> ⚠️ **Important:** During Python installation on Windows, check **"Add Python to PATH"**

---

## 📦 STEP-BY-STEP SETUP

### STEP 1: Extract the Project

If you received a ZIP file, extract it to your desired folder:

```bash
# Windows: Right-click → Extract All
# Or use command line:
cd C:\Users\YourName\Documents
tar -xf eventhub.zip
cd eventhub
```

```bash
# macOS/Linux:
cd ~/Documents
tar -xf eventhub.zip
cd eventhub
```

---

### STEP 2: Create Virtual Environment

A virtual environment keeps project dependencies isolated.

```bash
# ═══════════════════════════════════════
# WINDOWS (Command Prompt / PowerShell)
# ═══════════════════════════════════════

# Create virtual environment
python -m venv venv

# Activate it
venv\Scripts\activate

# You should see: (venv) C:\...\eventhub>
```

```bash
# ═══════════════════════════════════════
# macOS / Linux (Terminal)
# ═══════════════════════════════════════

# Create virtual environment
python3 -m venv venv

# Activate it
source venv/bin/activate

# You should see: (venv) user@machine:~/eventhub$
```

> 💡 **To deactivate** later: just type `deactivate`

---

### STEP 3: Install All Dependencies

```bash
pip install -r requirements.txt
```

This will install:
- Django 4.2.7 (web framework)
- Pillow 10.1.0 (image handling)
- python-dotenv 1.0.0 (environment variables)
- razorpay 1.4.1 (payment gateway)
- qrcode 7.4.2 (QR code generation)
- reportlab 4.0.7 (PDF generation)
- celery 5.3.4 (background tasks)
- redis 5.0.1 (message broker)
- django-crispy-forms 2.1 (form styling)
- crispy-bootstrap5 0.7 (Bootstrap 5 forms)

**Expected output:**
```
Successfully installed Django-4.2.7 Pillow-10.1.0 ...
```

---

### STEP 4: Configure Environment Variables

```bash
# Copy the example file
cp .env.example .env        # macOS/Linux
copy .env.example .env      # Windows
```

Now **edit the `.env` file** with any text editor (Notepad, VS Code, etc.):

```
# ═══════════════════════════════════════
# REQUIRED SETTINGS
# ═══════════════════════════════════════

SECRET_KEY=your-django-secret-key-change-this-in-production
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# ═══════════════════════════════════════
# RAZORPAY TEST KEYS (REQUIRED FOR PAYMENTS)
# ═══════════════════════════════════════
# Get FREE test keys from: https://dashboard.razorpay.com/
# 1. Sign up → 2. Switch to Test Mode → 3. Settings → API Keys → Generate

RAZORPAY_KEY_ID=rzp_test_your_key_id_here
RAZORPAY_KEY_SECRET=your_secret_key_here

# ═══════════════════════════════════════
# CELERY/REDIS (OPTIONAL - for background tasks)
# ═══════════════════════════════════════
# Install Redis: https://redis.io/download
# Or skip this - app works without Redis for basic features

CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0
```

> 🔑 **Get Razorpay Test Keys:**
> 1. Go to https://dashboard.razorpay.com/
> 2. Sign up with email
> 3. Switch to **Test Mode** (toggle at top right)
> 4. Go to **Settings → API Keys**
> 5. Click **Generate Key**
> 6. Copy Key ID and Key Secret to your `.env`

---

### STEP 5: Create Database Tables

```bash
python manage.py migrate
```

This creates all necessary database tables (SQLite file: `db.sqlite3`).

**Expected output:**
```
Operations to perform:
  Apply all migrations: admin, auth, bookings, contenttypes, core, events, payments, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  ...
```

---

### STEP 6: Create Admin Account

```bash
python manage.py createsuperuser
```

Enter when prompted:
```
Email: admin@eventhub.com
Username: admin
First name: Admin
Last name: User
Password: your_secure_password
Password (again): your_secure_password
```

> ⚠️ Password won't show on screen as you type (security feature)

---

### STEP 7: Add Sample Categories (Optional but Recommended)

```bash
python manage.py shell
```

Then type this Python code:

```python
from events.models import Category

categories = [
    ('Music', 'fa-music', '#e74c3c'),
    ('Technology', 'fa-laptop-code', '#3498db'),
    ('Sports', 'fa-running', '#2ecc71'),
    ('Food & Drink', 'fa-utensils', '#f39c12'),
    ('Business', 'fa-briefcase', '#9b59b6'),
    ('Arts', 'fa-palette', '#1abc9c'),
    ('Health', 'fa-heartbeat', '#e91e63'),
    ('Education', 'fa-graduation-cap', '#ff9800'),
]

for name, icon, color in categories:
    Category.objects.get_or_create(name=name, defaults={'icon': icon, 'color': color})

print("✅ 8 categories created!")
exit()
```

---

### STEP 8: Run the Development Server

```bash
python manage.py runserver
```

**Expected output:**
```
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues.

June 04, 2026 - 20:17:00
Django version 4.2.7, using settings 'eventhub.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.
```

🎉 **Open your browser and go to: http://127.0.0.1:8000/**

---

## 🌐 HOW TO USE THE APP

### 1. Register as a User
- Go to: http://127.0.0.1:8000/register/
- Fill in your details
- **Check "Register as Event Organizer"** if you want to create events
- Submit → Auto-login

### 2. Create an Event (Organizer Only)
- Click **"Create Event"** in navbar
- Fill event details (title, description, venue, date/time)
- Add at least one ticket tier (name, price, quantity)
- Set status to "Published"
- Save

### 3. Browse & Book Events
- Go to **"Events"** page
- Search/filter events
- Click **"Get Tickets"**
- Select ticket tier and quantity
- Fill attendee details
- Click **"Book Now"**

### 4. Make Payment (Razorpay Test)
- You'll see Razorpay checkout popup
- Use these **test card details**:
  - **Card Number:** `5267 3181 8797 5449`
  - **Expiry:** Any future date (e.g., 12/30)
  - **CVV:** Any 3 digits (e.g., 123)
  - **OTP:** `1234`
- Click **Pay**

### 5. View Your Ticket
- After payment, see your booking confirmation
- QR code is auto-generated
- Click **"Download Ticket"** for PDF

### 6. Admin Panel
- Go to: http://127.0.0.1:8000/admin/
- Login with superuser credentials
- Manage all users, events, bookings, payments

---

## 🗂️ PROJECT FILE STRUCTURE

```
eventhub/
│
├── 📁 eventhub/              ← Project configuration
│   ├── __init__.py
│   ├── settings/
│   │   ├── __init__.py
│   │   └── base.py           ← All Django settings
│   ├── urls.py               ← Main URL routing
│   ├── wsgi.py               ← WSGI application
│   └── asgi.py               ← ASGI application
│
├── 📁 core/                  ← User authentication
│   ├── __init__.py
│   ├── admin.py              ← User admin config
│   ├── apps.py
│   ├── forms.py              ← Registration & profile forms
│   ├── models.py             ← Custom User model
│   ├── urls.py               ← Login, register, profile URLs
│   └── views.py              ← Home, register, profile, dashboard
│
├── 📁 events/                ← Event management
│   ├── __init__.py
│   ├── admin.py              ← Event admin config
│   ├── apps.py
│   ├── forms.py              ← Event & ticket forms
│   ├── models.py             ← Event, Category, TicketTier
│   ├── urls.py               ← Event list, detail, create, edit
│   └── views.py              ← All event views
│
├── 📁 bookings/              ← Ticket booking system
│   ├── __init__.py
│   ├── admin.py              ← Booking admin config
│   ├── apps.py
│   ├── models.py             ← Booking model
│   ├── urls.py               ← Book, detail, download, cancel
│   └── views.py              ← Booking logic, QR codes, PDF
│
├── 📁 payments/              ← Razorpay integration
│   ├── __init__.py
│   ├── admin.py              ← Payment admin config
│   ├── apps.py
│   ├── models.py             ← Payment model
│   ├── urls.py               ← Checkout, verify, failed
│   └── views.py              ← Razorpay order creation & verification
│
├── 📁 templates/             ← All HTML templates
│   ├── base.html               ← Main layout template
│   ├── core/
│   │   ├── home.html
│   │   ├── login.html
│   │   ├── register.html
│   │   ├── profile.html
│   │   └── dashboard.html
│   ├── events/
│   │   ├── event_list.html
│   │   ├── event_detail.html
│   │   ├── event_form.html
│   │   ├── organizer_dashboard.html
│   │   ├── event_attendees.html
│   │   └── category_events.html
│   ├── bookings/
│   │   ├── booking_detail.html
│   │   └── cancel_booking.html
│   └── payments/
│       └── checkout.html
│
├── 📁 static/                ← CSS, JavaScript, images
│   ├── css/
│   │   └── style.css           ← Custom styles
│   └── js/
│       └── main.js             ← JavaScript functions
│
├── 📁 media/                 ← User uploads (auto-created)
│   ├── events/                 ← Event images
│   ├── qr_codes/               ← Generated QR codes
│   └── avatars/                ← User avatars
│
├── 📄 .env                   ← Environment variables (you create this)
├── 📄 .env.example           ← Environment template
├── 📄 db.sqlite3             ← SQLite database (auto-created)
├── 📄 manage.py              ← Django management script
├── 📄 requirements.txt       ← Python dependencies
└── 📄 README.md              ← Full documentation
```

---

## 🛠️ COMMON ERRORS & FIXES

### Error 1: "'python' is not recognized"
**Fix:** Python is not in PATH. Use `py` instead of `python`, or reinstall Python and check "Add to PATH".

### Error 2: "No module named 'django'"
**Fix:** Virtual environment not activated or dependencies not installed.
```bash
# Re-activate and install
venv\Scripts\activate      # Windows
source venv/bin/activate    # Mac/Linux
pip install -r requirements.txt
```

### Error 3: "Migration errors / table already exists"
**Fix:** Delete database and start fresh.
```bash
# Windows
del db.sqlite3

# Mac/Linux
rm db.sqlite3

# Then re-run
python manage.py migrate
python manage.py createsuperuser
```

### Error 4: "Razorpay payment popup not opening"
**Fix:** Check your `.env` file:
- Key ID must start with `rzp_test_` (not `rzp_live_`)
- Key Secret must match exactly
- No extra spaces in values

### Error 5: "Static files (CSS) not loading"
**Fix:**
```bash
python manage.py collectstatic
# Type 'yes' when prompted
```

### Error 6: "Port 8000 already in use"
**Fix:** Use a different port.
```bash
python manage.py runserver 8080
# Then visit: http://127.0.0.1:8080/
```

---

## 🧪 TEST CARD DETAILS (Razorpay)

Use these for testing payments - **NO REAL MONEY IS CHARGED**:

| Field | Value |
|-------|-------|
| Card Number | `5267 3181 8797 5449` |
| Expiry | Any future date (e.g., `12/30`) |
| CVV | Any 3 digits (e.g., `123`) |
| Name | Any name |
| OTP | `1234` |

---

## 🌐 ALL URL ROUTES

| URL | What It Does | Who Can Access |
|-----|-------------|----------------|
| `/` | Homepage with featured events | Everyone |
| `/register/` | Create new account | Everyone |
| `/login/` | Login | Everyone |
| `/logout/` | Logout | Logged-in users |
| `/profile/` | Edit profile | Logged-in users |
| `/dashboard/` | My tickets & bookings | Logged-in users |
| `/events/` | Browse all events | Everyone |
| `/events/create/` | Create new event | Organizers only |
| `/events/dashboard/` | Organizer stats | Organizers only |
| `/events/<slug>/` | Event detail page | Everyone |
| `/events/<slug>/edit/` | Edit event | Event organizer |
| `/events/<slug>/attendees/` | View attendees | Event organizer |
| `/events/category/<slug>/` | Events by category | Everyone |
| `/bookings/book/<slug>/` | Book ticket | Logged-in users |
| `/bookings/detail/<id>/` | View booking details | Booking owner |
| `/bookings/download/<id>/` | Download PDF ticket | Booking owner |
| `/bookings/cancel/<id>/` | Cancel booking | Booking owner |
| `/payments/checkout/<id>/` | Payment page | Booking owner |
| `/admin/` | Django admin panel | Superusers only |

---

## 🚀 DEPLOYMENT (Optional)

For production deployment:

1. **Set DEBUG=False** in `.env`
2. **Use PostgreSQL** instead of SQLite
3. **Set strong SECRET_KEY**
4. **Configure real email backend** (SendGrid, AWS SES)
5. **Use production Razorpay keys** (live mode)
6. **Deploy to:**
   - PythonAnywhere (free tier)
   - Render.com
   - Heroku
   - AWS/DigitalOcean VPS

---

## 📞 NEED HELP?

If you get stuck:

1. Check the **error message** carefully
2. Look at the **Common Errors** section above
3. Check Django documentation: https://docs.djangoproject.com/
4. Check Razorpay docs: https://razorpay.com/docs/

---

**Happy Coding! 🎉**
