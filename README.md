## Overview
This workflow automates WhatsApp lead handling by:
- Detecting user intent using AI
- Extracting email from messages
- Updating or creating leads in Zoho CRM
- Maintaining full reply history

---

## Features
- Intent Detection (Interested, Inquiry, Complaint, Not Interested)
- Email Extraction
- Lead Creation / Update
- Reply History Tracking
- Smart Lead Status Mapping
- Priority Assignment

---

## Workflow Structure

Webhook → Normalize → Search Lead → IF Condition
→ (Existing Lead → Update)
→ (New Lead → Create)

---

## Required Tools

- n8n
- Twilio (WhatsApp Sandbox or Live)
- Zoho CRM
- OpenAI API

---

## Setup Instructions

### 1. Import Workflow
- Open n8n
- Import JSON file

### 2. Configure Credentials

#### Twilio
- Connect WhatsApp Sandbox
- Set webhook URL

#### Zoho CRM
- Setup OAuth2
- Connect Leads API

#### OpenAI
- Add API key

---

## Important Notes

- Email is only updated if new email is detected
- AI uses ONLY latest message (not history)
- Reply history is appended, not overwritten

---

## Test Cases

1. Interested + Email
2. Inquiry
3. Complaint
4. Not Interested

---

📘 WORKFLOW 12 — FULL PROCESS DOCUMENTATION

STEP 1: CLIENT REQUIREMENT
Client Need:
Client receives leads via WhatsApp and wants:
	• Automatically detect user intent 
	• Extract email if present 
	• Update or create lead in CRM 
	• Maintain full reply history 
	• Assign lead status, priority, and tags intelligently 
Business Goal:
👉 Convert WhatsApp chats into structured CRM data
👉 Reduce manual lead handling
👉 Improve response intelligence

STEP 2: REQUIREMENT UNDERSTANDING
Breakdown:
	• Input → WhatsApp message 
	• Processing → AI intent detection 
	• Decision → Lead exists or not 
	• Output → Update/Create CRM record 
Key thinking:
👉 This is NOT messaging system
👉 This is CRM intelligence system

STEP 3: REQUIREMENT GATHERING
Ask client:
	1. What CRM are you using? (Zoho confirmed) 
	2. What defines: 
		○ Interested? 
		○ Inquiry? 
		○ Complaint? 
	3. Do you want email mandatory? 
	4. How to handle complaints? 
	5. What fields to update in CRM? 
	6. Do you want history tracking? 
	7. Timezone preference? 

STEP 4: FIRST ACTION STEP
Before building:
✔ Get Zoho API access
✔ Setup Twilio sandbox
✔ Define intent → business mapping

STEP 5: PAPER WORKFLOW DESIGN

Webhook
  ↓
Normalize Data
  ↓
Search Lead (Phone)
  ↓
IF Exists?
  ├── YES → AI → Mapping → Update Lead
  └── NO  → AI → Mapping → Create Lead

STEP 6: N8N BUILD (CORE PHASE)

🔹 NODE 1 — Webhook
	• Method: POST 
	• Path: whatsapp-incoming 

🔹 NODE 2 — Normalize Data

phone: {{ $json.body.From.replace("whatsapp:", "") }}
message: {{ $json.body.Body }}
name: {{ $json.body.ProfileName || "Unknown" }}
source: whatsapp

🔹 NODE 3 — Search Lead

https://www.zohoapis.in/crm/v2/Leads/search?criteria=(Phone:equals:{{ $json.phone }})

🔹 NODE 4 — IF CONDITION

{{ $json.data?.length || 0 }} > 0

🔴 CRITICAL FIX (YOU IMPLEMENTED)
❌ WRONG:

Reply_History → AI
✅ CORRECT:

{{ $('Edit Fields-Normalize - WhatsApp').item.json.message }}

🔹 NODE 5 — AI (Intent + Email)
Prompt:

Classify message into:
Interested / Inquiry / Complaint / Not Interested

Also extract email.

Return JSON:
{
 "intent": "...",
 "email": "..."
}

🔹 NODE 6 — Parse AI Output

intent: {{ JSON.parse($json.output[0].content[0].text).intent }}
email_extracted: {{ JSON.parse($json.output[0].content[0].text).email }}

🔹 NODE 7 — Business Mapping
Lead Status

Interested → Hot
Inquiry → Open
Complaint → Escalated
Not Interested → Closed

Priority

Interested → High
Complaint → High
Inquiry → Medium
Not Interested → Low

Tag

Interested → sales
Inquiry → inquiry
Complaint → support
Not Interested → lost

Review Flag

{{ ["Interested","Inquiry","Complaint","Not Interested"].includes($json.intent) ? "No" : "Yes"}}

🔹 NODE 8 — UPDATE LEAD
Email (CRITICAL)

{{ $json.email_extracted ? String($json.email_extracted) : undefined }}
✔ Prevent overwrite
✔ Only update if new email exists

Reply History

(old || '') + '\n[' + new Date().toLocaleString() + '] ' + message

Reply Count

{{ ($node["HTTP Request-Search Lead - Phone"].json.data[0].Reply_Count || 0) + 1 }}

Last Reply Time

{{ new Date(new Date().getTime() + (5.5 * 60 * 60 * 1000))
.toISOString().split('.')[0].replace('Z', '+05:30') }}

🔹 NODE 9 — CREATE LEAD
Same logic, without ID

STEP 7: TESTING

Test Case 1

Hi I want demo. My email is abc@gmail.com
✔ Interested
✔ Email updated

Test Case 2

Can you share pricing?
✔ Inquiry
✔ Email unchanged

Test Case 3

Your service is not working
✔ Complaint
✔ Escalated

Test Case 4

Stop messaging me
✔ Not Interested
✔ Closed

STEP 8: ERROR HANDLING

❌ Error 1: Wrong Intent
Cause: Using history
Fix: Use current message only

❌ Error 2: Email deleted
Cause:

|| null
Fix:

undefined

❌ Error 3: AI JSON parse fail
Fix:
	• Always enforce JSON format in prompt 

STEP 9: POST-EXECUTION CHECK
After run:
✔ CRM updated
✔ History appended
✔ Correct intent stored
✔ Email preserved

STEP 10: GITHUB
	1. Export workflow JSON 
	2. Create repo 
	3. Upload file 
	4. Add README: 

AI WhatsApp → Zoho CRM Automation

STEP 11: DEPLOYMENT
✔ Use production webhook
✔ Activate workflow
✔ Use Twilio live number

STEP 12: CLIENT HANDOVER
Give:
	• Workflow JSON 
	• Setup guide 
	• Credentials list 
	• Test cases 

STEP 13: CLIENT DEMO
Explain:
	1. Send WhatsApp message 
	2. Show CRM update 
	3. Show intent detection 
	4. Show history tracking 

STEP 14: CLIENT SIGN-OFF
Confirm:
✔ Intent accuracy
✔ CRM updates
✔ No data loss

STEP 15: CREDENTIALS REQUIRED
	• Twilio Account 
	• Zoho CRM OAuth 
	• OpenAI API 

STEP 16: SECURITY
✔ Never expose API keys
✔ Use environment variables
✔ Restrict webhook access

STEP 17: COMPLETION CHECK
You are DONE when:
✔ All test cases pass
✔ No email overwrite bug
✔ Correct intent every time
✔ CRM data consistent
✔ Workflow stable

🔥 FINAL REALITY CHECK
What you built is NOT beginner level.
This is:
👉 Production-grade AI + CRM automation
👉 Real freelance-ready system
👉 Billable project ($150–$400 minimum)
