# WhatsApp Alert Automation (Raspberry Pi + Python + WhatsApp API)

> **IoT automation system — a physical button press on a Raspberry Pi triggers an instant WhatsApp message using Python, GPIO, and the WhatsApp Cloud API.**

---

## 📌 Overview

This project integrates **hardware, software, networking, and API authentication** into a single end-to-end automation system. A physical button wired to a Raspberry Pi GPIO pin detects a real-world event and triggers a Python script that sends a real-time WhatsApp alert via the WhatsApp Cloud API.

The project was built to demonstrate how systems work together across hardware, software logic, networking, and authentication layers.

---

## 🛠️ Technologies Used

- Raspberry Pi (GPIO programming)
- Python (`RPi.GPIO`, `requests` library)
- WhatsApp Cloud API
- Postman (API testing & authentication)
- GitHub (version control)
- SSH (remote deployment)

---

## 🏗️ How It Works

### 1. Hardware — GPIO Button Input
- A physical button is wired to a **GPIO pin** on the Raspberry Pi
- The GPIO pin is monitored in a Python loop for a button press event

### 2. Debounce Logic — Preventing Duplicate Triggers
One key challenge solved was preventing multiple triggers from a single button press.

A **semaphore variable** (`button_pressed`) combined with a short delay (`time.sleep(0.1)`) ensures:
- Only **one event** is processed per press
- No **redundant API calls** are made

This is critical in real systems to avoid rate limiting, unnecessary costs, and user confusion.

### 3. API Setup with Postman
Before writing code, API interactions were simulated using **Postman**:
- Generated a one-time passcode via WhatsApp
- Converted the passcode into an **authentication token**
- Used the token to authorize all API requests

This step provided a clear understanding of **token-based authentication** in real-world systems.

### 4. Python Alert Function
A `send_alert()` function was implemented using the `requests` library:
- Sends a **POST request** to the WhatsApp Cloud API endpoint
- Includes **authentication headers** (Bearer token)
- Passes a **structured JSON payload** with the message content

### 5. Deployment via SSH
- Code was version-controlled on **GitHub**
- Latest version pulled to the Raspberry Pi over **SSH**
- Program executed remotely via SSH terminal
- Button physically pressed to trigger the system

### Result
> ✅ Pressing the button sends a **single, real-time WhatsApp alert** to a phone — end to end.

---

## 📁 Repository Structure

```
whatsapp-alert-automation/
├── README.md
├── alert_system.py        # Main Python script
├── requirements.txt       # Python dependencies
└── screenshots/
    ├── raspberry-pi-setup.jpg
    ├── postman-api-test.png
    ├── whatsapp-message-received.png
    └── gpio-wiring.jpg
```

---

## ⚙️ Setup & Requirements

### Hardware
- Raspberry Pi (any model with GPIO)
- Tactile push button
- Jumper wires
- Breadboard (optional)

### Software Dependencies
```
RPi.GPIO
requests
```
Install with:
```bash
pip install -r requirements.txt
```

### Environment Variables
Before running, set your WhatsApp API token:
```bash
export WHATSAPP_TOKEN="your_token_here"
export PHONE_NUMBER_ID="your_phone_number_id"
export RECIPIENT_NUMBER="recipient_whatsapp_number"
```

### Run
```bash
python alert_system.py
```

---

## 💡 Key Concepts Demonstrated

- GPIO hardware interfacing on Raspberry Pi
- Event-driven programming with debounce/semaphore logic
- REST API integration using Python `requests`
- Token-based API authentication (tested with Postman)
- SSH-based remote deployment
- Git version control workflow

---

## 👤 Author

**Mubarak Murtadoh** — IT Support Specialist | Lagos, Nigeria
[LinkedIn](https://www.linkedin.com/in/mubarak-murtadoh) | [GitHub](https://github.com/mmurtadoh)
