# 🔵 WhatsApp AI Chatbot (v4 - Qdrant Vector Memory)

This directory contains a premium, highly optimized **n8n AI Chatbot workflow** that integrates with **Twilio WhatsApp Sandbox**, the **Groq LLM (Llama 3.3 70B)**, and **Qdrant Vector Database** for long-term semantic memory. The bot stores, embeds, and retrieves conversational context for each user dynamically using their WhatsApp phone number.

---

## 🌟 Key Features & Upgrades
* **Vector Database Memory:** Replaced slow Google Sheets queries with a high-performance vector search in Qdrant. Context is retrieved semantically using embeddings.
* **Jina Embeddings v3:** Uses Jina AI's advanced `jina-embeddings-v3` model (1024 dimensions) optimized for task-specific performance (`retrieval.query` for searching and `retrieval.passage` for storage).
* **Isolated Multi-Tenant Storage:** Stores memories with user-specific isolation using Qdrant's payload tenant index on the `phone_number` field.
* **Duplicate Detection:** Employs an advanced `Is Duplicate?` check powered by vector matches to ignore webhook retries.
* **Perfect Alignment:** The workflow is perfectly arranged on horizontal grid lines with clear Sticky Notes.

---

## 🛠️ Step-by-Step Setup Guide

### 1. Create a Free Qdrant Cloud Cluster
1. Sign up for a free account at [Qdrant Cloud](https://cloud.qdrant.io/).
2. Create a free-tier cluster (typically hosted on AWS or GCP).
3. Once the cluster is created, copy your **Cluster URL** (e.g., `https://xxxxxx.gcp.cloud.qdrant.io`) and generate an **API Key**.

---

### 2. Initialize the Qdrant Collection & Index
Run the following commands using a terminal or an API client (like Postman/curl) to set up your vector collection with the correct schema and multi-tenant index. Replace `<QDRANT_URL>` and `<QDRANT_API_KEY>` with your credentials.

> [!IMPORTANT]
> The vector dimension **must be set to 1024** to match the default output size of `jina-embeddings-v3`.

#### A. Create the Collection
```bash
curl -X PUT "https://<QDRANT_URL>/collections/whatsapp_memories" \
  -H "api-key: <QDRANT_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "vectors": {
      "size": 1024,
      "distance": "Cosine"
    }
  }'
```

#### B. Create the Tenant Payload Index
This ensures fast lookup and isolation so search queries only look at messages matching the sender's phone number:
```bash
curl -X PUT "https://<QDRANT_URL>/collections/whatsapp_memories/index" \
  -H "api-key: <QDRANT_API_KEY>" \
  -H "Content-Type: application/json" \
  -d '{
    "field_name": "phone_number",
    "field_schema": {
      "type": "keyword",
      "is_tenant": true
    }
  }'
```

---

### 3. Set Up Environment Variables
Add the following variables to your n8n configuration/server environment:

| Variable | Description | Example Value |
|----------|-------------|---------------|
| `GROQ_API_KEY` | Groq API Key (used for chat completion) | `gsk_xxxx...` |
| `JINA_API_KEY` | Jina AI API Key (used for embeddings) | `jina_xxxx...` |
| `QDRANT_URL` | Qdrant Cluster URL (no trailing slash) | `https://xxxxxx.gcp.cloud.qdrant.io` |
| `QDRANT_API_KEY` | Qdrant API Key | `xxxxxx...` |

---

### 4. Configure Twilio WhatsApp Sandbox
1. Head to the [Twilio Console](https://console.twilio.com/).
2. Navigate to **Messaging** ➔ **Try it out** ➔ **Send a WhatsApp Message**.
3. Join the Sandbox by texting the required code from your phone to the Sandbox number (e.g., `+1 415 523 8886`).
4. Note your **Account SID** and **Auth Token**.

---

### 5. Import the Workflow JSON
1. Open n8n.
2. Click the three dots at the top-right and select **Import from File**.
3. Select `whatsapp-ai-chatbot-groq.json`.

---

### 6. Link Credentials in n8n
1. Open the **Twilio Send Message** node and update/configure your Twilio Credential with your SID and Token.
2. Verify that the HTTP Request nodes pointing to Groq and Qdrant use standard header authorization using the environment variables set in Step 3.

---

### 7. Connect Webhook via ngrok
1. Expose your local n8n port (typically `5678`):
   ```bash
   ngrok http 5678
   ```
2. Double-click the **Webhook** node in n8n.
3. Copy the **Production URL** (or **Test URL** for development).
4. Replace `localhost:5678` with your ngrok forwarding domain (e.g., `https://xxxx.ngrok-free.app/webhook/whatsapp`).
5. Go to Twilio Console's Sandbox settings and paste this Webhook URL under **"When a message comes in"** (method: POST). Save changes.

---

## 🚀 Testing the Bot
1. Click **Listen for test event** on the n8n **Webhook** node.
2. Send a WhatsApp message to your Twilio Sandbox number, e.g., `"Hello! My favorite programming language is JavaScript."`
3. Check the Qdrant Cloud Dashboard or run a query to verify that the message and response vectors have been upserted into the collection.
4. Send a follow-up message: `"What language do I like?"`
5. The bot should correctly recall: `"You mentioned that your favorite programming language is JavaScript."` by retrieving semantic memory from Qdrant.
