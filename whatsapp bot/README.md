# 🟢 WhatsApp AI Chatbot (Modernized v3 - Google Sheets Memory)

This directory contains a premium, highly optimized **n8n AI Chatbot workflow** that integrates with **Twilio WhatsApp Sandbox**, the **Groq API (Llama 3.3 70B)**, and **Google Sheets** for persistent conversational memory. The bot stores and remembers user information across multiple conversations using their WhatsApp number.

---

## 🌟 Key Features & Modernizations
* **Stateful Google Sheets Memory:** Upgraded from stateless to stateful! Uses Google Sheets as a database to persist, search, and retrieve conversational context (the last 10 messages) for each user.
* **Webhook Retry Deduplication:** Integrates an advanced check node (`Is Duplicate?`) to prevent duplicate database writes and duplicate Twilio responses caused by Twilio webhook retries during high latency API calls.
* **Native Webhook Integration:** Uses a high-performance **Webhook node (POST)** to allow instant `200 OK` acknowledgment, preventing Twilio webhook timeout warnings.
* **Advanced Error Handling:** The workflow safely continues as a normal stateless chatbot if no history exists for a user and registers new memory records automatically.
* **Realistic Typing Latency:** Simulates a realistic typing delay of 2 seconds before sending replies.
* **Perfect Alignment & Organization:** Fully organized nodes aligned on horizontal grid lines with beautifully color-coded Sticky Notes.

---

## 🛠️ Step-by-Step Setup Guide

### 1. Google Sheets Memory Setup
1. Create a Google Sheet.
2. In the first tab (named `Sheet1`), create the following header columns in row 1 (exactly as written):
   * `PhoneNumber`
   * `Role`
   * `Message`
   * `Timestamp`
3. Copy the Spreadsheet ID from the URL (the alphanumeric string between `/d/` and `/edit`).

---

### 2. Host Environment Variables
Ensure the following environment variables are loaded in your n8n server/instance:
```bash
GROQ_API_KEY=gsk_...       # Your Groq API Key
SPREADSHEET_ID=1A2B3C...   # Your Google Sheet Spreadsheet ID
```

---

### 3. Configure Twilio WhatsApp Sandbox
1. Go to the [Twilio Console](https://console.twilio.com/).
2. Under **Messaging** ➔ **Try it out** ➔ **Send a WhatsApp Message**.
3. Activate the WhatsApp Sandbox by sending the join code from your phone to the Sandbox number (e.g., `+1 415 523 8886`).
4. Copy your **Account SID** and **Auth Token** to use in n8n.

---

### 4. Import the Workflow to n8n
1. Open your n8n workspace.
2. Click on the three dots at the top right of the canvas and select **Import from File**.
3. Select `whatsapp-ai-chatbot-groq.json`.
4. The workflow will render beautifully with color-coded **Sticky Notes** guiding you through each section.

---

### 5. Setup Credentials in n8n
1. Double-click the **Twilio Send Message** node and configure your Twilio Account SID and Auth Token.
2. Double-click any of the **Google Sheets** nodes, and under **Credential to connect with**, link your Google OAuth2 account credentials.

---

### 6. Link the Twilio Sandbox to your n8n Webhook (via ngrok)
1. Double-click the **Webhook** node in n8n.
2. If running locally, start ngrok to expose your local n8n instance:
   ```bash
   ngrok http 5678
   ```
3. Copy the **Production URL** (or **Test URL** for manual testing) from the n8n Webhook node.
4. Replace `localhost:5678` with your ngrok forwarding domain (e.g., `https://xxxx.ngrok-free.app/webhook/whatsapp`).
5. Go to the Twilio Console Sandbox settings.
6. Under **Sandbox Configuration**, paste your n8n Webhook URL into the **"When a message comes in"** input field (ensure the method is POST).
7. Save Sandbox settings in Twilio.

---

## 🚀 Execution & Testing
1. Click **Listen for test event** on the **Webhook** node.
2. Send a WhatsApp message (e.g., `"My name is Surya."`) to your Twilio Sandbox number.
3. Check your Google Sheet to verify that the message is logged, the bot replies, and the reply is logged as well!
4. Send another message (e.g., `"What is my name?"`). The bot should reply: `"Your name is Surya."` by fetching the memory context from Google Sheets.
5. Activate the workflow to run it 24/7.
