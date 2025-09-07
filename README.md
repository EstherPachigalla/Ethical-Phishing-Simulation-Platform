
# Ethical Phishing Simulation Platform

A **safe, educational phishing simulation platform** built with Flask.
⚠️ **Disclaimer:** This tool is for **training and awareness only**, to be used **in lab environments** or with **explicit, written consent** from all participants. It does **not** collect credentials or sensitive information.

---

## 🚀 Features

* **Customizable Campaigns** – Create and send awareness emails using Jinja templates.
* **Email Delivery** – Uses SMTP (Sendmail/Postfix or any SMTP relay).
* **User Consent** – Only sends to participants with explicit consent.
* **Open Tracking** – Transparent 1×1 pixel tracker for safe analytics.
* **Click Tracking** – Logs clicks and redirects to an educational landing page.
* **Educational Landing Page** – Explains phishing risks, signs, and safe practices.
* **Dashboard API** – JSON stats for sent, opens, clicks, and rates.
* **PDF Reporting** – Download campaign summary reports in PDF.
* **SQLite Database** – Lightweight storage for users, campaigns, and events.

---

## 🛠️ Tech Stack

* **Backend**: Flask (Python)
* **Database**: SQLite
* **Mail Delivery**: SMTP (Sendmail/Postfix or external relay)
* **Frontend**: Basic HTML/CSS templates (extendable with React/JS)
* **Reporting**: ReportLab (PDF generation)

---

## ⚡ Quick Start

### 1. Clone the Repo

```bash
git clone https://github.com/your-username/ethical-phishing-simulation-platform.git
cd ethical-phishing-simulation-platform
```

### 2. Setup Environment

Install dependencies:

```bash
pip install flask reportlab
```

Set SMTP environment variables:

```bash
export SMTP_SERVER=smtp.example.com
export SMTP_PORT=587
export SMTP_USER=your_user
export SMTP_PASS=your_pass
export FROM_ADDR=phishing-sim@example.com
```

### 3. Run the App

```bash
python ethical-phishing-simulation-flask-app.py
```

The app will run at: `http://127.0.0.1:5000/`

---

## 📌 API Endpoints

* **Setup DB**: `GET /setup`
* **Add User**: `POST /add_user` (`email`, `name`, `consent`)
* **Create Campaign**: `POST /create_campaign` (`name`)
* **Send Campaign**: `POST /send_campaign/<campaign_id>` (`subject`, `body`)
* **Open Tracker**: `/track/open/<event_id>.png`
* **Click Tracker**: `/track/click/<token>`
* **Dashboard JSON**: `GET /dashboard/<campaign_id>`
* **PDF Report**: `GET /report/<campaign_id>`

---

## 📊 Example Dashboard JSON

```json
{
  "campaign_id": 1,
  "sent": 10,
  "opens": 6,
  "clicks": 2,
  "open_rate_pct": 60.0,
  "click_rate_pct": 20.0
}
```

---

## ✅ Safety & Ethics Checklist

* Obtain **written consent** from all participants.
* Use only in **controlled lab/test environments**.
* Never request **passwords or personal data**.
* Provide clear **opt-out instructions**.
* Retain logs only as long as necessary for training.

---

## 📌 Future Improvements

* Web-based UI for campaign management.
* Richer analytics dashboards (charts & graphs).
* Scheduling and throttling for larger campaigns.
* Integration with SIEM/logging systems.

---
