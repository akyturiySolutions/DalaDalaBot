# 💧 Dala Dala Water — WhatsApp Chatbot
**ChemiChemi Halisi | Natural Still Water**

A fully self-hosted WhatsApp chatbot for Dala Dala Water.
Built with Node.js, hosted free on Render.com, connected via Meta WhatsApp Cloud API.

---

## Features
- Bilingual (English & Swahili)
- Full order flow with M-Pesa payment instructions
- Automatic order confirmation to customer + notification to owner
- 7-day and 14-day return customer reminders
- Weekly business report sent to your WhatsApp
- VIP customer recognition after 5 orders
- Feedback collection after delivery
- Admin API to view and update orders

---

## Setup Steps

### Step 1 — Meta WhatsApp API
1. Go to developers.facebook.com
2. Create a Business App
3. Add WhatsApp product
4. Note your Phone Number ID and Access Token

### Step 2 — Deploy to Render.com (Free)
1. Push this repo to GitHub
2. Go to render.com → New Web Service
3. Connect your GitHub repo
4. Set Build Command: `npm install`
5. Set Start Command: `npm start`
6. Add Environment Variables (from .env.example)
7. Deploy — you get a free URL like https://daladala-bot.onrender.com

### Step 3 — Connect Webhook to Meta
1. Go to your Meta App → WhatsApp → Configuration
2. Webhook URL: `https://your-render-url.onrender.com/webhook`
3. Verify Token: same as your WEBHOOK_VERIFY_TOKEN in .env
4. Subscribe to: messages

### Step 4 — Test
Send "Hi" to your WhatsApp Business number and the bot will respond!

---

## Admin Commands
View all orders:
```
GET /admin/orders?secret=YOUR_ADMIN_SECRET
```

Mark order as delivered (sends feedback message to customer):
```
POST /admin/deliver/ORDER_ID
```

Update order status:
```
POST /admin/status/ORDER_ID/DISPATCHED?secret=YOUR_ADMIN_SECRET
```

---

## File Structure
```
src/
  index.js      ← Main server & webhook handler
  handler.js    ← Conversation logic (the brain)
  messages.js   ← All scripts in English & Swahili
  session.js    ← Tracks customer conversation state
  whatsapp.js   ← Sends messages via Meta API
  reminders.js  ← Automated follow-up scheduler
```

---

*Built for Dala Dala Water, Tsavo Area, Mombasa County, Kenya* 🇰🇪
