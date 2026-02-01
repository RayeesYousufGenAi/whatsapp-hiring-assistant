# WhatsApp Hiring Assistant - Deployment Guide

Step-by-step guide to deploy the Catalyst Hiring Solutions WhatsApp hiring assistant.

---

## Prerequisites

- ✅ n8n instance (self-hosted or cloud)
- ✅ Google account with Sheets access
- ✅ WhatsApp Business API access (or WhatsApp Cloud API)
- ✅ The workflow JSON file

---

## Step 1: Setup Google Sheets

### 1.1 Verify Candidate Sheets

Ensure these sheets exist and are accessible:

**WFH Candidates Sheet:**
- URL: https://docs.google.com/spreadsheets/d/1GeQfAdToCo5BhfXP713hVtV22EPP5qhSkcRFkk_asBs/edit
- Sheet Name: `Sheet1`
- Required Columns: Timestamp, Name, Phone, Message, Work Preference, Job Match

**WFO Gurugram Candidates Sheet:**
- URL: https://docs.google.com/spreadsheets/d/1cSxHupbK7J81pqSnfDh1zrSBhn2V5OmvbHlPio6NLsQ/edit
- Sheet Name: `Sheet1`
- Required Columns: Timestamp, Name, Phone, Message, Work Preference, Job Match

### 1.2 Add Column Headers

In both sheets, add these headers in Row 1:
```
Timestamp | Name | Phone | Message | Work Preference | Job Match
```

---

## Step 2: Configure n8n Credentials

### 2.1 Google Sheets OAuth2

1. Go to n8n → **Credentials** → **New**
2. Select **Google Sheets OAuth2 API**
3. Click **Connect my account**
4. Authorize with your Google account
5. Name it: `Google Sheets Account`
6. Save the credential

### 2.2 Update Workflow JSON

Before importing, update the credential references in the JSON:

Find these two nodes and update the credential ID:
```json
"credentials": {
  "googleSheetsOAuth2Api": {
    "id": "your-actual-credential-id",
    "name": "Google Sheets Account"
  }
}
```

**How to find your credential ID:**
1. In n8n, go to Credentials
2. Click on your Google Sheets credential
3. Copy the ID from the URL (e.g., `https://n8n.example.com/credentials/123` → ID is `123`)

---

## Step 3: Import Workflow

### 3.1 Import JSON

1. In n8n, go to **Workflows** → **Import from File**
2. Upload `whatsapp_hiring_assistant.json`
3. Click **Import**

### 3.2 Verify Nodes

Check that all 16 nodes are imported:
- ✅ WhatsApp Webhook
- ✅ Extract Message Data
- ✅ Check First Message
- ✅ Is First Message?
- ✅ Format Greeting
- ✅ Analyze Keywords
- ✅ Needs Clarification?
- ✅ Ask Clarification
- ✅ Is WFH?
- ✅ Format WFH Job
- ✅ Is WFO Gurugram?
- ✅ Format WFO Job
- ✅ General Response
- ✅ Save to WFH Sheet
- ✅ Save to WFO Sheet
- ✅ Send WhatsApp Response

---

## Step 4: Configure WhatsApp Webhook

### 4.1 Get Webhook URL

1. Click on the **WhatsApp Webhook** node
2. Copy the **Production URL**
3. It will look like: `https://your-n8n.com/webhook/whatsapp-hiring-webhook`

### 4.2 Configure WhatsApp Business API

**For WhatsApp Cloud API:**
1. Go to Meta Developer Console
2. Navigate to WhatsApp → Configuration
3. Add webhook URL: `https://your-n8n.com/webhook/whatsapp-hiring-webhook`
4. Subscribe to `messages` event
5. Set verify token (if required)

**For Third-Party WhatsApp API (e.g., Twilio, MessageBird):**
1. Go to your provider's dashboard
2. Configure webhook for incoming messages
3. Set URL to your n8n webhook
4. Configure message format to match expected payload

### 4.3 Expected Webhook Payload

The workflow expects this format:
```json
{
  "from": "+919876543210",
  "message": "User message text",
  "name": "User Name",
  "timestamp": "2026-02-01T12:00:00Z"
}
```

**If your WhatsApp provider uses a different format**, update the **Extract Message Data** code node accordingly.

---

## Step 5: Test the Workflow

### 5.1 Activate Workflow

1. Click **Active** toggle in the workflow
2. Ensure it's enabled

### 5.2 Test Scenarios

**Test 1: First Message**
- Send: `Hi`
- Expected: Greeting message with group links

**Test 2: WFH Request**
- Send: `I'm looking for work from home jobs`
- Expected: Virtual Assistant job details
- Verify: Entry in WFH Google Sheet

**Test 3: WFO Request**
- Send: `I want office job in Gurgaon for BFSI`
- Expected: BFSI job details
- Verify: Entry in WFO Google Sheet

**Test 4: Unclear Request**
- Send: `I need a job`
- Expected: Clarifying questions

**Test 5: Keyword Variations**
- Send: `remote virtual assistant position`
- Expected: VA job details

### 5.3 Check Google Sheets

After each test, verify that candidate data is saved correctly in the appropriate sheet.

---

## Step 6: Customize Keywords (Optional)

### 6.1 Add New WFH Keywords

Edit the **Analyze Keywords** node:

```javascript
const wfhKeywords = [
  'work from home', 'wfh', 'remote', 'work at home', 'home based', 'from home',
  // Add your new keywords here
  'telecommute', 'online job', 'home office'
];
```

### 6.2 Add New WFO Keywords

```javascript
const wfoKeywords = [
  'work from office', 'wfo', 'office', 'gurgaon', 'gurugram', 'onsite', 'on site',
  // Add your new keywords here
  'noida', 'delhi'
];
```

### 6.3 Add New Job Keywords

```javascript
const bfsiKeywords = [
  'bfsi', 'capital market', 'wealth management', 'clearing', 'settlement',
  // Add your new keywords here
  'mutual fund', 'insurance', 'loan processing'
];
```

---

## Step 7: Add New Jobs (Future Expansion)

### 7.1 Create New Google Sheet

1. Create a new Google Sheet for the new job category
2. Add same column headers
3. Note the Sheet ID from the URL

### 7.2 Add New Job Response

1. Duplicate the **Format WFH Job** or **Format WFO Job** node
2. Update the response message
3. Update the `sheetType` value

### 7.3 Add New Google Sheets Node

1. Duplicate **Save to WFH Sheet** node
2. Update Document ID to new sheet
3. Update column mappings

### 7.4 Update Routing Logic

Add new IF node to check for the new job category and route accordingly.

---

## Troubleshooting

### Issue 1: Google Sheets Not Saving

**Symptoms:** Workflow runs but no data in sheets

**Solutions:**
- ✅ Check Google Sheets credential is connected
- ✅ Verify sheet IDs are correct
- ✅ Ensure column headers match exactly
- ✅ Check sheet permissions (must have edit access)

### Issue 2: Webhook Not Receiving Messages

**Symptoms:** No workflow executions when sending WhatsApp messages

**Solutions:**
- ✅ Verify webhook URL is correct in WhatsApp API
- ✅ Check workflow is activated
- ✅ Test webhook with manual POST request
- ✅ Check WhatsApp API subscription settings

### Issue 3: Wrong Job Response

**Symptoms:** User gets incorrect job details

**Solutions:**
- ✅ Check keyword matching in **Analyze Keywords** node
- ✅ Verify IF node conditions
- ✅ Test with different keyword variations
- ✅ Add more specific keywords

### Issue 4: Clarification Loop

**Symptoms:** Bot keeps asking clarifying questions

**Solutions:**
- ✅ Check `needsClarification` logic
- ✅ Verify keyword arrays include common variations
- ✅ Add more keywords to reduce ambiguity

---

## Monitoring & Maintenance

### Daily Checks

- ✅ Review Google Sheets for new candidates
- ✅ Check workflow execution logs for errors
- ✅ Monitor WhatsApp API quota/limits

### Weekly Tasks

- ✅ Analyze common unclear messages
- ✅ Add new keywords based on patterns
- ✅ Review and respond to candidates

### Monthly Tasks

- ✅ Update job details if changed
- ✅ Review keyword effectiveness
- ✅ Optimize response messages

---

## Cost Breakdown

| Service | Cost |
|---------|------|
| n8n (self-hosted) | FREE (hosting costs only) |
| Google Sheets API | FREE |
| WhatsApp Cloud API | FREE (1000 conversations/month) |
| **Total** | **FREE** (within limits) |

---

## Support & Resources

**Workflow Files:**
- Main Workflow: `whatsapp_hiring_assistant.json`
- Implementation Plan: `implementation_plan.md`
- Task Breakdown: `task.md`

**Google Sheets:**
- WFH Candidates: [Sheet Link](https://docs.google.com/spreadsheets/d/1GeQfAdToCo5BhfXP713hVtV22EPP5qhSkcRFkk_asBs/edit)
- WFO Candidates: [Sheet Link](https://docs.google.com/spreadsheets/d/1cSxHupbK7J81pqSnfDh1zrSBhn2V5OmvbHlPio6NLsQ/edit)

**Contact:**
- WhatsApp: +91 97977 13791

---

## Summary

✅ **No Paid AI APIs** - Pure rule-based logic
✅ **Google Sheets Integration** - Automatic candidate storage
✅ **Scalable Design** - Easy to add new jobs and keywords
✅ **Automated Responses** - Instant job details to candidates
✅ **Smart Classification** - Work preference and job matching

**Ready to deploy!** Follow the steps above and your WhatsApp hiring assistant will be live.
