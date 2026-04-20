# WhatsApp Booking System

WhatsApp-based automated booking system. Customers can book services via WhatsApp automatically.

---

## 📺 Live Demo

[![WhatsApp Booking System Demo](https://img.youtube.com/vi/ItshRKQ8NxQ/0.jpg)](https://youtu.be/ItshRKQ8NxQ)

*Click the image above to watch the demo video*

---

## ✨ Features

- ✅ 24/7 booking via WhatsApp
- ✅ Direct format: `book 2 courts at 7pm for 1 hour on 2026-12-25`
- ✅ Step-by-step conversation: `I want to book`
- ✅ Automatic availability check
- ✅ Slot locking (10 minutes)
- ✅ Payment link generation
- ✅ Admin dashboard (Airtable)
- ✅ Owner WhatsApp notification

---

## 🛠 Tech Stack

- **Backend:** Python Flask
- **WhatsApp API:** Twilio
- **Database:** Airtable
- **Frontend:** HTML/CSS

---

## 📖 How It Works
WhatsApp → Twilio → Flask → Airtable → Reply → Admin Panel

text

1. Customer sends message to WhatsApp number
2. Twilio forwards message to Flask webhook
3. System parses message and checks availability
4. Booking saved in Airtable database
5. Confirmation sent back to customer via WhatsApp
6. Admin manages all bookings from web panel
7. Owner receives WhatsApp notification for new bookings

---

## 🚀 Quick Start

```bash
git clone https://github.com/jasoncl007/whatsapp-booking-system.git
cd whatsapp-booking-system
pip install -r requirements.txt
python app.py
Then open: http://localhost:5000/admin

📂 Project Structure
text
whatsapp-booking-system/
├── app.py
├── requirements.txt
├── README.md
└── templates/
    └── admin.html
📞 Contact & Hire Me
Platform	Link
Fiverr	https://www.fiverr.com/s/gDbPkmL
LinkedIn	https://www.linkedin.com/in/muhammad-kamrul-hasan-8048a061/
GitHub	jasoncl007
YouTube	Demo Video
Email	jasoncl007@gmail.com
