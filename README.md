# 🦷 WhatsApp AI Chatbot for a Dental Clinic (n8n)

![WhatsApp AI Dental Chatbot banner](whatsapp-banner.jpg)

An AI receptionist that lives on **WhatsApp**. Patients message the clinic, and the bot answers questions about treatments and clinic FAQs and **books appointments** straight into Google Calendar and Google Sheets, 24/7.

Built with **n8n**, the **WhatsApp Business Cloud API**, a **Groq LLM** AI agent, and **Google Workspace**.

---

## ✨ What it does

- 💬 **Replies on WhatsApp automatically** to every incoming text message
- 🧠 **AI agent with memory**: remembers the conversation so patients don't have to repeat themselves
- 🦷 **Answers treatment questions** using a Google Sheet of treatments and prices
- ❓ **Answers clinic FAQs** (timings, location, policies) from a FAQ sheet
- 📅 **Books appointments**: collects the patient's name, email, WhatsApp number, treatment, preferred date and time, checks the calendar, and confirms the slot
- 📝 **Saves every booking** to Google Sheets for the clinic team

## 🔄 How it works

```
WhatsApp message
      │
      ▼
Filter: only incoming text messages
      │
      ▼
AI Agent (Groq LLM + conversation memory)
  ├── Tool: Get Treatment        → Google Sheets
  ├── Tool: Clinic FAQs          → Google Sheets
  └── Tool: Appointment booking  → sub-workflow
      │
      ▼
Send reply on WhatsApp
```

**Appointment booking sub-workflow**

```
Called by the AI agent
      │
      ▼
Check availability in Google Calendar
      │
  Is the time free?
   ├── Yes → Create calendar event → Save to Google Sheets → Send confirmation
   └── No  → Tell the patient the slot is taken
```

### 🧩 Workflow in n8n

![WhatsApp AI Dental Chatbot n8n workflow](whatsapp-workflow.png)

## 🎬 Demo Video

▶️ **[Watch the demo video](whatsapp-demo.mp4)**

## 🛠️ Tech Stack

| Tool | Used for |
|---|---|
| n8n | Workflow automation |
| WhatsApp Business Cloud API | Receiving and sending messages |
| Groq (LLM) | AI agent brain |
| n8n Simple Memory | Conversation memory |
| Google Sheets | Treatments, FAQs and booking records |
| Google Calendar | Checking availability and creating appointments |

## 📁 Files

| File | What it is |
|---|---|
| `whatsapp-chatbot.json` | Main WhatsApp AI agent workflow |
| `appointment-booking-subworkflow.json` | Booking sub-workflow called by the agent |

## 🚀 How to use

1. Import both `.json` files into n8n (**Workflows → Import from file**).
2. Add your own credentials: WhatsApp Business Cloud API, Groq, Google Sheets, Google Calendar.
3. Replace the placeholders (`YOUR_SHEET_ID`, `YOUR_CALENDAR`, `YOUR_PHONE_NUMBER_ID`, etc.) with your own values.
4. In the main workflow, point the booking tool to your imported sub-workflow.
5. Activate both workflows.

> 🔒 All API keys, phone numbers, sheet IDs and calendar IDs have been removed from these files.

---

Built by **[Zunaiba Sheikh](https://github.com/zunaibasultana567-stack)** · [Portfolio](https://zunaiba-portfolio-new.vercel.app) · [LinkedIn](https://www.linkedin.com/in/zunaiba-sheikh)
