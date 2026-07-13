# 🦷 AI Dental Receptionist

An AI-powered voice receptionist that automates dental appointment booking using **Vapi**, **n8n**, **Google Calendar**, **Google Sheets**, and **Gmail**.

Instead of manually answering appointment calls, the AI receptionist collects patient information through natural voice conversations and automatically schedules appointments.

---

# 🎥 Demo

> 📹 Demo Video: (https://www.linkedin.com/posts/ayaan-ishaq-a724a9328_ai-aiagents-automation-ugcPost-7479476886864216064-mddF/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFKnnLYBxxWENex8_1bYSQjKteubQhr9F_0)

---

# ✨ Features

- 🤖 AI-powered voice conversations
- 📞 24/7 appointment booking
- 🗓️ Automatic Google Calendar scheduling
- 📊 Google Sheets patient database
- 📧 Automatic confirmation emails
- 🔗 Webhook-based automation
- ⚡ Real-time workflow execution with n8n

---

# 🏗️ System Architecture

```text
Patient
    │
    ▼
Vapi Voice Agent
    │
    ▼
Webhook
    │
    ▼
n8n Workflow
    │
    ├──────────────┐
    ▼              ▼
Google Sheets   Google Calendar
    │              │
    └──────┬───────┘
           ▼
 Confirmation Email
```

---

# ⚙️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Vapi | Voice AI Agent |
| n8n | Workflow Automation |
| Google Calendar API | Appointment Scheduling |
| Google Sheets API | Patient Database |
| Gmail API | Confirmation Emails |
| Webhooks | Communication between services |

---

# 📂 Project Structure

```text
.
├── workflow.json
├── README.md
├── screenshots/
│   ├── workflow.png
│   ├── vapi.png
│   ├── calendar.png
│   ├── google-sheet.png
│   └── email.png
└── assets/
```

---

# 🔄 Workflow

1. Patient starts a conversation with the AI.
2. AI collects:
   - Name
   - Phone Number
   - Email
   - Dental Service
   - Preferred Date
   - Preferred Time
3. AI calls the n8n webhook.
4. n8n:
   - Creates Google Calendar event
   - Stores patient information in Google Sheets
   - Sends confirmation email
5. Appointment successfully booked.

---

# 📸 Screenshots

### Voice Conversation

(Add Screenshot)

---

### n8n Workflow

(Add Screenshot)

---

### Google Calendar Event

(Add Screenshot)

---

### Google Sheets

(Add Screenshot)

---

### Confirmation Email

(Add Screenshot)

---

# 🚀 Future Improvements

- Appointment cancellation
- Appointment rescheduling
- Calendar availability checking
- SMS reminders
- CRM Integration
- Multi-location support
- Multiple dentists support
- HIPAA-compliant deployment

---

# 💼 Business Value

This project demonstrates how conversational AI can automate repetitive administrative tasks for:

- Dental Clinics
- Medical Practices
- Salons
- Law Firms
- Real Estate Agencies
- Appointment-Based Businesses

---

# 👨‍💻 Author

**Muhammad Ayaan**

AI Automation Developer

📧 muhammadayaan2217@gmail.com

LinkedIn:
https://www.linkedin.com/in/ayaan-ishaq-a724a9328/

GitHub:
https://github.com/muhammadayaan22

---

⭐ If you found this project interesting, consider giving it a star!
