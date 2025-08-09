# 📱 WhatsApp to Google Sheets Bot (No-Code Automation Tools)

A no-code automation project built with **Make.com**, **Twilio WhatsApp**, and **Google Sheets** to collect user preferences via WhatsApp and log them automatically in a spreadsheet.

## 🚀 Setup Instructions

1. **Import the JSON scenario** into your Make.com account.
2. **Configure Twilio WhatsApp sandbox**:

   * Connect Twilio account.
   * Create a webhook for incoming messages.
3. **Set up Google Sheets**:

   * Create a sheet with columns:

     * **A1:** Phone Number 📞
     * **B1:** Timestamp ⏰
     * **C1:** Preference 🎯
4. **Map fields in Make**:

   * Webhook → Twilio → Router (validation) → Google Sheets (Append Row).

## 🔄 Workflow

1. **User sends a WhatsApp message** to the Twilio number.
2. **Make webhook** captures the message.
3. **Router** checks if the input is valid.
4. **Valid responses** get logged into Google Sheets with timestamp.
5. **Invalid responses** trigger a prompt to re-enter the choice.

## 🛠 Tools Used

* **Make.com** 🧩 – Automation platform for creating workflows without coding.
* **Twilio WhatsApp API** 💬 – For sending/receiving WhatsApp messages.
* **Google Sheets** 📊 – For storing collected data.

## 📚 Learnings

* How to integrate WhatsApp with Google Sheets via Make.
* Creating conditional logic (Routers) for input validation.
* Using webhooks effectively.

## ✅ Benefits

* **No code required** – Drag, drop, and connect.
* **Real-time logging** – Data is saved instantly.
* **Custom validation** – Ensures only valid inputs are stored.
* **Easily shareable** – Showcase automation via JSON scenario export.

## 📸 Screenshots

![Bot in Action](assets/bot.png)
![Google Sheets Logging](assets/sheets.png)
![Workflow Diagram](assets/workflow.png)
