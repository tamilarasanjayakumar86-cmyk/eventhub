# 🎫 EventHub - Event Booking & Ticketing Platform

A full-stack Django web application for discovering events, booking tickets, and managing events with Razorpay payment integration.

---

## 📋 Requirements

### System Requirements
- **Python** 3.10 or higher
- **pip** (Python package manager)
- **Git** (optional, for cloning)

### Python Packages (auto-installed)
| Package | Version | Purpose |
|---------|---------|---------|
| Django | 4.2.7 | Web framework |
| Pillow | 10.1.0 | Image handling |
| python-dotenv | 1.0.0 | Environment variables |
| razorpay | 1.4.1 | Payment gateway |
| qrcode | 7.4.2 | QR code generation |
| reportlab | 4.0.7 | PDF ticket generation |
| celery | 5.3.4 | Background tasks |
| redis | 5.0.1 | Message broker |
| django-crispy-forms | 2.1 | Form rendering |
| crispy-bootstrap5 | 0.7 | Bootstrap 5 forms |

---

## 🚀 How to Run the Project

### Step 1: Extract the Project
```bash
# If you received a ZIP file, extract it
cd eventhub/
```

### Step 2: Create Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables
```bash
# Copy the example environment file
cp .env.example .env

# Edit .env and add your Razorpay test keys
# Get test keys from: https://dashboard.razorpay.com/
```

**Your .env file should look like:**
```
SECRET_KEY=your-django-secret-key-here
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1

# Razorpay Test Keys
RAZORPAY_KEY_ID=rzp_test_your_key_here
RAZORPAY_KEY_SECRET=your_secret_here

CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0
```

### Step 5: Run Database Migrations
```bash
python manage.py migrate
```

### Step 6: Create Superuser (Admin)
```bash
python manage.py createsuperuser
# Enter email, username, password when prompted
```

### Step 7: Load Sample Data (Optional)
```bash
# Create sample categories
python manage.py shell -c "
from events.models import Category
categories = [
    ('Music', 'fa-music', '#e74c3c'),
    ('Technology', 'fa-laptop-code', '#3498db'),
    ('Sports', 'fa-running', '#2ecc71'),
    ('Food & Drink', 'fa-utensils', '#f39c12'),
    ('Business', 'fa-briefcase', '#9b59b6'),
    ('Arts', 'fa-palette', '#1abc9c'),
]
for name, icon, color in categories:
    Category.objects.get_or_create(name=name, defaults={'icon': icon, 'color': color})
print('Categories created!')
"
```

### Step 8: Run the Development Server
```bash
python manage.py runserver
```

Open your browser and go to: **http://127.0.0.1:8000/**

---

## 🗂️ Project Structure

```
eventhub/
├── eventhub/              # Project configuration
│   ├── settings/          # Settings modules
│   ├── urls.py            # Main URL routing
│   ├── wsgi.py            # WSGI config
│   └── asgi.py            # ASGI config
├── core/                  # User authentication & profiles
│   ├── models.py          # Custom User model
│   ├── forms.py           # Registration & profile forms
│   ├── views.py           # Home, login, register, profile
│   └── urls.py            # Core URL patterns
├── events/                # Event management
│   ├── models.py          # Event, Category, TicketTier
│   ├── forms.py           # Event creation forms
│   ├── views.py           # Event list, detail, create, edit
│   └── urls.py            # Events URL patterns
├── bookings/              # Ticket booking
│   ├── models.py          # Booking model
│   ├── views.py           # Book, view, cancel, check-in
│   └── urls.py            # Bookings URL patterns
├── payments/              # Razorpay integration
│   ├── models.py          # Payment model
│   ├── views.py           # Checkout, verify, fail
│   └── urls.py            # Payments URL patterns
├── templates/             # HTML templates
│   ├── base.html          # Base template
│   ├── core/              # Home, login, register, profile
│   ├── events/            # Event list, detail, form
│   ├── bookings/          # Booking detail, cancel
│   └── payments/          # Checkout page
├── static/                # CSS, JS, images
│   ├── css/style.css      # Custom styles
│   └── js/main.js         # JavaScript
├── media/                 # User uploads (images, QR codes)
├── requirements.txt       # Python dependencies
├── .env.example           # Environment template
└── manage.py              # Django management script
```

---

## 🔑 Key Features

### For Attendees
- Browse events by category, city, date
- Search events by name or description
- Book tickets with multiple tiers
- Secure payment via Razorpay
- Auto-generated QR code tickets
- Download tickets as PDF
- View booking history
- Cancel bookings with refund

### For Organizers
- Create events with multiple ticket tiers
- Upload event images
- View sales dashboard
- Track attendees
- QR code check-in system
- Manage event status

### For Admins
- Full Django admin panel
- Manage users, events, bookings
- View all payments

---

## 💳 Razorpay Test Mode Setup

1. Go to [Razorpay Dashboard](https://dashboard.razorpay.com/)
2. Sign up and switch to **Test Mode**
3. Go to Settings → API Keys
4. Generate new test keys
5. Copy **Key ID** and **Key Secret** to your `.env` file

**Test Card Details:**
- Card Number: `5267 3181 8797 5449`
- Expiry: Any future date
- CVV: Any 3 digits
- OTP: `1234`

---

## 🌐 URL Routes

| URL | Description |
|-----|-------------|
| `/` | Homepage |
| `/register/` | User registration |
| `/login/` | User login |
| `/logout/` | Logout |
| `/profile/` | Edit profile |
| `/dashboard/` | My tickets |
| `/events/` | Browse all events |
| `/events/create/` | Create event (organizer) |
| `/events/dashboard/` | Organizer dashboard |
| `/events/<slug>/` | Event detail |
| `/events/<slug>/edit/` | Edit event |
| `/events/<slug>/attendees/` | View attendees |
| `/bookings/book/<slug>/` | Book ticket |
| `/bookings/detail/<id>/` | View booking |
| `/bookings/download/<id>/` | Download PDF ticket |
| `/bookings/cancel/<id>/` | Cancel booking |
| `/payments/checkout/<id>/` | Payment checkout |
| `/admin/` | Django admin panel |

---

## 🛠️ Troubleshooting

### "No module named 'django'"
```bash
# Make sure virtual environment is activated
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
pip install -r requirements.txt
```

### "Migration errors"
```bash
# Delete db.sqlite3 and re-run migrations
rm db.sqlite3
python manage.py migrate
python manage.py createsuperuser
```

### "Static files not loading"
```bash
python manage.py collectstatic
```

### "Razorpay payment not working"
- Check your `.env` file has correct test keys
- Ensure you're using test mode keys (start with `rzp_test_`)
- Check browser console for JavaScript errors

---

## 📱 Demo Flow

1. **Register** as a new user (check "Organizer" to create events)
2. **Login** with your credentials
3. **Create an Event** (if organizer) or **Browse Events**
4. **Select a ticket tier** and quantity
5. **Enter attendee details** and click "Book Now"
6. **Pay with Razorpay** using test card
7. **View your ticket** with QR code
8. **Download PDF ticket** for offline use

---

## 📝 Notes

- This project uses **SQLite** for simplicity (production: use PostgreSQL)
- Email uses **console backend** (prints to terminal; production: use SMTP)
- Celery/Redis is configured but **not required** for basic functionality
- All payments are in **test mode** — no real money is charged

---

Built with ❤️ using Django + Bootstrap 5 + Razorpay
