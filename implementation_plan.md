# Implementation Plan: WhatsApp Hiring Assistant Agent

Complete technical plan for building a rule-based WhatsApp hiring assistant for Catalyst Hiring Solutions.

---

## User Review Required

> [!IMPORTANT]
> **No Paid APIs:** This design uses ONLY rule-based keyword matching in JavaScript Code nodes. No OpenAI, Anthropic, or paid LLM services.

> [!IMPORTANT]
> **Google Sheets Credentials:** You'll need to configure Google Sheets OAuth2 credentials in n8n before deployment.

> [!WARNING]
> **WhatsApp Integration:** This workflow assumes you have a WhatsApp Business API webhook configured. The webhook will receive messages in a specific format that needs to match the extraction logic.

---

## Proposed Changes

### Component 1: Webhook & Message Processing

#### [NEW] Webhook Trigger Node
**Purpose:** Receive WhatsApp messages

**Configuration:**
- HTTP Method: POST
- Path: `whatsapp-hiring-webhook`
- Response Mode: `responseNode` (respond later)
- Authentication: None (or configure as needed)

**Expected Payload:**
```json
{
  "from": "+919876543210",
  "message": "I'm looking for work from home jobs",
  "timestamp": "2026-02-01T12:00:00Z",
  "name": "John Doe"
}
```

#### [NEW] Extract Message Data (Code Node)
**Purpose:** Extract and normalize message data

**Logic:**
```javascript
// Extract message details
const body = $input.first().json.body || $input.first().json;
const message = (body.message || body.text || '').toLowerCase().trim();
const from = body.from || body.sender || 'unknown';
const name = body.name || body.senderName || 'Candidate';

return [{
  json: {
    originalMessage: message,
    from: from,
    name: name,
    timestamp: new Date().toISOString(),
    sessionId: from
  }
}];
```

---

### Component 2: First Message Detection & Greeting

#### [NEW] Check Message History (Code Node)
**Purpose:** Detect if this is the first message from this user

**Logic:**
```javascript
// Simple check - in production, you'd check against a database
// For now, we'll use a simple heuristic: if message is very short or generic greeting
const message = $json.originalMessage;
const greetingKeywords = ['hi', 'hello', 'hey', 'start', 'hii', 'hlo'];

const isFirstMessage = greetingKeywords.some(keyword => 
  message === keyword || message.startsWith(keyword + ' ')
);

return [{
  json: {
    ...$json,
    isFirstMessage: isFirstMessage
  }
}];
```

#### [NEW] IF Node - First Message Check
**Purpose:** Route to greeting or classification

**Condition:**
- Field: `{{ $json.isFirstMessage }}`
- Operation: `equals`
- Value: `true`

**Outputs:**
- TRUE → Send Greeting
- FALSE → Analyze Message

#### [NEW] Send Greeting Message (Set Node)
**Purpose:** Format the initial greeting

**Fields:**
```json
{
  "message": "Hi 👋\nThank you for contacting Catalyst Hiring Solutions!\n\nPlease join the below links for regular job updates:\n\n🔹 Job Update Group:\nhttps://chat.whatsapp.com/GvUNXdXS2uE1yytN8O1CoJ\n\n🔹 Job Update Channel:\nhttps://whatsapp.com/channel/0029VbAoqo2Dp2QEmwpMXI2K\n\n👉 Also, please reply and mention:\n1️⃣ Which job vacancy you are interested in\n2️⃣ Work preference (Work From Home / Work From Office)\n\nOur team will connect with you shortly 😊",
  "requiresFollowup": true
}
```

---

### Component 3: Keyword Analysis & Classification

#### [NEW] Analyze Keywords (Code Node)
**Purpose:** Extract work preference and job keywords using rule-based logic

**Logic:**
```javascript
const message = $json.originalMessage;

// Work Preference Detection
const wfhKeywords = ['work from home', 'wfh', 'remote', 'work at home', 'home based'];
const wfoKeywords = ['work from office', 'wfo', 'office', 'gurgaon', 'gurugram', 'onsite'];

let workPreference = 'unclear';
let confidence = 0;

// Check WFH
for (const keyword of wfhKeywords) {
  if (message.includes(keyword)) {
    workPreference = 'wfh';
    confidence = 0.9;
    break;
  }
}

// Check WFO (only if not already WFH)
if (workPreference === 'unclear') {
  for (const keyword of wfoKeywords) {
    if (message.includes(keyword)) {
      workPreference = 'wfo_gurugram';
      confidence = 0.9;
      break;
    }
  }
}

// Job Keywords for WFO Gurugram
const bfsiKeywords = [
  'bfsi', 'capital market', 'wealth management', 'clearing', 'settlement',
  'tax operations', 'asset servicing', 'corporate actions', 'trading',
  'voice support', 'chat support', 'customer service', 'backend'
];

let jobMatch = 'general';
for (const keyword of bfsiKeywords) {
  if (message.includes(keyword)) {
    jobMatch = 'bfsi_capital_markets';
    break;
  }
}

// VA Keywords for WFH
const vaKeywords = ['virtual assistant', 'va', 'assistant', 'admin', 'support'];
for (const keyword of vaKeywords) {
  if (message.includes(keyword) && workPreference === 'wfh') {
    jobMatch = 'virtual_assistant';
    break;
  }
}

return [{
  json: {
    ...$json,
    workPreference: workPreference,
    jobMatch: jobMatch,
    confidence: confidence,
    needsClarification: workPreference === 'unclear'
  }
}];
```

#### [NEW] IF Node - Needs Clarification
**Purpose:** Ask follow-up questions if unclear

**Condition:**
- Field: `{{ $json.needsClarification }}`
- Operation: `equals`
- Value: `true`

**TRUE Output → Ask Clarifying Question:**
```
"Thank you for your interest! 😊

To help you better, could you please specify:

1️⃣ Are you looking for Work From Home or Work From Office roles?
2️⃣ Which type of role interests you? (e.g., Virtual Assistant, BFSI, Customer Support)

Please reply with your preference."
```

---

### Component 4: Google Sheets Integration

#### [NEW] Google Sheets - Read Master Jobs
**Purpose:** Fetch available jobs from master sheet (for future expansion)

**Configuration:**
- Operation: `Read`
- Document: Master Jobs Sheet (to be created)
- Sheet: `Jobs`
- Range: `A:D` (Job Keyword, Work Type, Message Template, Form Link)

**Note:** For MVP, we'll use hardcoded messages. This node prepares for future expansion.

#### [NEW] Google Sheets - Save WFH Candidate
**Purpose:** Save candidate to WFH sheet

**Configuration:**
- Operation: `Append`
- Document ID: `1GeQfAdToCo5BhfXP713hVtV22EPP5qhSkcRFkk_asBs`
- Sheet: `Sheet1`
- Columns:
  - Timestamp: `{{ $json.timestamp }}`
  - Name: `{{ $json.name }}`
  - Phone: `{{ $json.from }}`
  - Message: `{{ $json.originalMessage }}`
  - Work Preference: `Work From Home`
  - Job Match: `{{ $json.jobMatch }}`

#### [NEW] Google Sheets - Save WFO Candidate
**Purpose:** Save candidate to WFO Gurugram sheet

**Configuration:**
- Operation: `Append`
- Document ID: `1cSxHupbK7J81pqSnfDh1zrSBhn2V5OmvbHlPio6NLsQ`
- Sheet: `Sheet1`
- Columns:
  - Timestamp: `{{ $json.timestamp }}`
  - Name: `{{ $json.name }}`
  - Phone: `{{ $json.from }}`
  - Message: `{{ $json.originalMessage }}`
  - Work Preference: `Work From Office - Gurugram`
  - Job Match: `{{ $json.jobMatch }}`

---

### Component 5: Response Logic

#### [NEW] IF Node - Work Preference Router
**Purpose:** Route based on work preference

**Condition:**
- Field: `{{ $json.workPreference }}`
- Operation: `equals`
- Value: `wfh`

**Outputs:**
- TRUE → WFH Response Flow
- FALSE → Check WFO

#### [NEW] IF Node - WFO Check
**Purpose:** Check if WFO Gurugram

**Condition:**
- Field: `{{ $json.workPreference }}`
- Operation: `equals`
- Value: `wfo_gurugram`

**Outputs:**
- TRUE → WFO Response Flow
- FALSE → General Response

#### [NEW] Set Node - WFH Job Message
**Purpose:** Format WFH Virtual Assistant job message

**Fields:**
```json
{
  "responseMessage": "🚀 HIRING: Virtual Assistant (VA) – Remote (Full-Time)\n\n📍 Work From Home / Anywhere\n⏰ Shifts (IST):\n• 06:30 PM – 03:30 AM\n• 09:30 PM – 06:30 AM\n\n💼 Experience Required:\n• Minimum 2+ years full-time experience\n• Excellent English communication\n• Strong organization & follow-up skills\n• Career stability (no frequent switches)\n\n🛑 Not Eligible:\n• Freelancers / Teachers\n• Career gaps > 2 months\n\n💰 Salary:\n• ₹6.5 LPA (Probation – 3 months)\n• ₹8.5 LPA after confirmation\n\n🖥️ Work Setup Required:\n• Windows Laptop (i3/i5 9th Gen+, 8GB RAM)\n• 100 Mbps internet\n• Professional workspace\n\n📝 Apply Here (Mandatory):\n👉 https://forms.gle/rDuTdL6yg9pmgYR29\n\n📲 WhatsApp: +91 97977 13791",
  "sheetType": "wfh"
}
```

#### [NEW] Set Node - WFO Job Message
**Purpose:** Format WFO BFSI job message

**Fields:**
```json
{
  "responseMessage": "🔥 WE'RE HIRING – CAPITAL MARKETS & BFSI ROLES 🔥\n\n📍 Location: Work From Office – Gurugram\n🏦 Process: International Backend & Chat – BFSI\n\n🧑💼 Open Positions:\n• Wealth Management\n• Clearing & Settlement\n• Tax Operations\n• Asset Servicing\n• Corporate Actions\n• Trading Operations\n• Voice Support (CS)\n• Chat Support (CS)\n\n💰 Salary:\n• Up to ₹32,000 CTC – Voice & Chat Support\n• Up to ₹39,000 CTC – Backend Roles\n\n🗓 Work Details:\n• 5 Working Days\n• 2 Rotational Week-Offs\n• Both-Side Cab (Within Hiring Zone)\n\n🎓 Eligibility:\n• Minimum 6 months experience (Mandatory)\n• Capital Markets / BFSI experience required\n• Immediate joiners preferred\n\n📞 Call / WhatsApp: +91 97977 13791\n\n📝 Apply Here (Mandatory):\nhttps://forms.gle/R4ScGvYXiCkSs8J29",
  "sheetType": "wfo"
}
```

#### [NEW] Respond to Webhook Node
**Purpose:** Send response back to WhatsApp

**Configuration:**
- Respond With: `json`
- Response Body: `{{ { "message": $json.responseMessage } }}`

---

## Workflow Architecture

```mermaid
graph TD
    A[WhatsApp Webhook] --> B[Extract Message Data]
    B --> C[Check First Message]
    C --> D{Is First Message?}
    D -->|Yes| E[Send Greeting]
    D -->|No| F[Analyze Keywords]
    F --> G{Needs Clarification?}
    G -->|Yes| H[Ask Clarifying Question]
    G -->|No| I{Work Preference?}
    I -->|WFH| J[Format WFH Message]
    I -->|WFO| K[Format WFO Message]
    I -->|Unclear| H
    J --> L[Save to WFH Sheet]
    K --> M[Save to WFO Sheet]
    L --> N[Respond to Webhook]
    M --> N
    H --> N
    E --> N
```

---

## Verification Plan

### Automated Tests

**Test Scenario 1: First Message**
- Input: `"Hi"`
- Expected: Greeting message with links and instructions

**Test Scenario 2: WFH Request**
- Input: `"I'm looking for work from home jobs"`
- Expected: VA job message + saved to WFH sheet

**Test Scenario 3: WFO Request**
- Input: `"I want office job in Gurgaon for BFSI"`
- Expected: BFSI job message + saved to WFO sheet

**Test Scenario 4: Unclear Request**
- Input: `"I need a job"`
- Expected: Clarifying question

**Test Scenario 5: Keyword Variations**
- Input: `"remote virtual assistant position"`
- Expected: VA job message

### Manual Verification

1. Test Google Sheets write permissions
2. Verify webhook response format matches WhatsApp API
3. Test all keyword combinations
4. Verify message formatting on WhatsApp

---

## Future Expansion Guide

### Adding New Jobs

**Step 1:** Create Master Jobs Sheet with columns:
- Job Keyword (comma-separated)
- Work Type (WFH/WFO)
- Message Template
- Form Link
- Sheet ID

**Step 2:** Update keyword analysis code to read from sheet

**Step 3:** Add new Google Sheets save nodes for new job types

### Adding New Keywords

**Option 1:** Update Code node keyword arrays
**Option 2:** Store keywords in Google Sheets and fetch dynamically

---

## Summary

**Key Features:**
- ✅ Rule-based keyword matching (NO paid AI)
- ✅ Google Sheets integration for candidate storage
- ✅ Automated greeting and job responses
- ✅ Clarifying questions for unclear inputs
- ✅ Scalable design for adding new jobs
- ✅ Clean, maintainable workflow

**Total Nodes:** ~15 nodes
**External Dependencies:** Google Sheets API (free)
**AI APIs Used:** NONE

**Ready for:** JSON generation and deployment
