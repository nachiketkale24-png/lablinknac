# 🧠 Technical Specification: LabLink AI Features Suite

**Version:** 1.0  
**Author:** Product Manager (Autonomous Pipeline)  
**Date:** 2026-04-19  
**Status:** AWAITING APPROVAL  

---

## 1. Executive Summary

This specification defines the architecture for integrating **five AI-powered features** into the LabLink blood bank management platform. All AI features are powered by **Google Gemini 1.5 Flash** (`gemini-1.5-flash`), called exclusively from the Express backend via the `@google/generative-ai` SDK. The frontend consumes AI endpoints through a new `aiService.js` module and renders results via a floating copilot widget, dashboard banners, and inline UI enhancements.

**Key constraint:** Zero changes to existing Mongoose schemas. All AI features are additive — they read existing data and produce ephemeral AI outputs (no new collections).

---

## 2. Requirements

### 2.1 Functional Requirements

| # | Feature | Trigger | Output |
|---|---------|---------|--------|
| F1 | **AI Copilot** | Admin types a natural language question in the floating chat widget | Conversational answer grounded in live DB stats (donor count, blood stock by group, active emergencies, pending requests) |
| F2 | **Predictive Stock Shortage Alert** | Dashboard page loads (auto-fetch on mount) | Banner listing blood groups predicted to hit critical stock within 7 days, based on current inventory + 30-day usage trend |
| F3 | **Smart SOS Donor Ranking** | Admin clicks "AI Rank Donors" on an active emergency | Ordered list of compatible donors scored by blood compatibility, donation frequency, recency, and reward tier |
| F4 | **AI Lab Result Interpreter** | Technician submits a lab result (after existing `submitResult` completes) | 2-3 sentence plain-English clinical summary flagging abnormal values |
| F5 | **AI Donor Outreach Messages** | Admin clicks "Generate Outreach" for a low-stock blood group | Personalized SMS-ready message per donor of matching blood group, urging donation |

### 2.2 Non-Functional Requirements

| Requirement | Target |
|-------------|--------|
| Latency per AI call | < 5 seconds (Gemini Flash) |
| Auth | All AI routes behind `isAuthenticated` middleware (admin JWT) |
| Error handling | Graceful fallback — if Gemini fails, return `{ success: false }` with human-readable error; never crash the server |
| Rate limiting | Max 30 AI calls/minute per user (enforced via in-memory counter in controller; upgradeable to Redis later) |
| Context window | Copilot sends minimal DB stats only (never raw PII to the LLM beyond aggregated counts) |
| Token budget | Each prompt capped at ~1,500 tokens input; responses limited via `maxOutputTokens: 512` |

---

## 3. Architecture & Tech Stack

### 3.1 Existing Stack (No Changes)

| Layer | Technology |
|-------|-----------|
| Frontend | React 19, Vite, Axios, Lucide React icons |
| Backend | Express 5, Mongoose 8, CommonJS modules |
| Database | MongoDB local at `mongodb://localhost:27017/lablink` |
| Auth | JWT dual-auth (`token` for admin, `hospitalToken` for hospital) via Passport.js |

### 3.2 New Dependency

| Package | Version | Purpose |
|---------|---------|---------|
| `@google/generative-ai` | `^0.24.0` | Official Gemini SDK for Node.js |

**Install command:**
```bash
cd blood-bank-backend && npm install @google/generative-ai
```

### 3.3 System Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    FRONTEND (React 19)                    │
│                                                          │
│  ┌─────────────────┐  ┌──────────────┐  ┌────────────┐  │
│  │ AICopilotWidget │  │ DashboardPage│  │EmergencySOS│  │
│  │ (floating chat) │  │ (+shortage   │  │PageNew     │  │
│  │                 │  │  banner)     │  │(+AI ranks) │  │
│  └────────┬────────┘  └──────┬───────┘  └─────┬──────┘  │
│           │                  │                │          │
│           └─────────┬────────┴────────────────┘          │
│                     │                                    │
│              ┌──────┴──────┐                             │
│              │ aiService.js│  (+ additions to api.js)    │
│              └──────┬──────┘                             │
└─────────────────────┼────────────────────────────────────┘
                      │ HTTP (Axios)
                      ▼
┌──────────────────────────────────────────────────────────┐
│                  BACKEND (Express 5)                      │
│                                                          │
│  server.js ──► ai.routes.js ──► aiController.js          │
│                                      │                   │
│                    ┌─────────────────┼──────────────┐    │
│                    │                 │              │    │
│               ┌────▼────┐    ┌──────▼──────┐  ┌────▼──┐ │
│               │ Mongoose │    │ Gemini SDK  │  │ Auth  │ │
│               │ Models   │    │ (1.5-flash) │  │ MW    │ │
│               └────┬─────┘    └──────┬──────┘  └───────┘ │
│                    │                 │                    │
└────────────────────┼─────────────────┼────────────────────┘
                     │                 │
                     ▼                 ▼
              ┌──────────┐     ┌──────────────┐
              │ MongoDB  │     │ Gemini API   │
              │ (local)  │     │ (Google)     │
              └──────────┘     └──────────────┘
```

---

## 4. File Plan

### 4.1 New Files

| File | Type | Module System |
|------|------|---------------|
| `blood-bank-backend/controllers/aiController.js` | Backend controller | CommonJS |
| `blood-bank-backend/routes/ai.routes.js` | Express router | CommonJS |
| `blood-bank-app/src/services/aiService.js` | Frontend API service | ES Modules |
| `blood-bank-app/src/components/shared/AICopilotWidget.jsx` | React component | ES Modules |

### 4.2 Modified Files

| File | Change Description |
|------|-------------------|
| `blood-bank-backend/server.js` | Add one line: `app.use('/api/ai', require('./routes/ai.routes'));` after line 77 |
| `blood-bank-app/src/services/api.js` | Add `aiAPI` export object with 5 methods |
| `blood-bank-app/src/pages/DashboardPage.jsx` | Import & render `<AICopilotWidget />` + `<ShortageAlertBanner />` |
| `blood-bank-app/src/pages/EmergencySOSPageNew.jsx` | Add "AI Rank Donors" button + ranked donor results panel |
| `blood-bank-backend/.env` | Add `GEMINI_API_KEY=<user's key>` |

---

## 5. Detailed API Design

### 5.1 POST `/api/ai/copilot`

**Auth:** `isAuthenticated` (admin JWT)

**Request Body:**
```json
{
  "message": "How many O+ units do we have?",
  "conversationHistory": [
    { "role": "user", "text": "..." },
    { "role": "model", "text": "..." }
  ]
}
```

**Controller Logic:**
1. Query live DB stats in parallel:
   - `Donor.countDocuments()` → totalDonors
   - `BloodSpecimen.aggregate([{ $match: { status: 'available' } }, { $group: { _id: '$bloodGroup', count: { $sum: 1 } } }])` → stockByGroup
   - `EmergencyRequest.countDocuments({ status: 'active' })` → activeEmergencies
   - `BloodRequest.countDocuments({ status: 'pending' })` → pendingRequests
   - `Donor.aggregate([{ $group: { _id: '$Bd_Bgroup', count: { $sum: 1 } } }])` → donorsByGroup
2. Build system prompt:
   ```
   You are LabLink AI Copilot, an expert blood bank management assistant.
   Answer based ONLY on the following live database statistics:
   - Total registered donors: {totalDonors}
   - Blood stock (available units): {JSON.stringify(stockByGroup)}
   - Donors by blood group: {JSON.stringify(donorsByGroup)}
   - Active emergencies: {activeEmergencies}
   - Pending blood requests: {pendingRequests}
   
   Rules:
   - Be concise (2-4 sentences max)
   - Only reference data provided above
   - If you don't have the data to answer, say so honestly
   - Format numbers clearly
   ```
3. Call `model.generateContent()` with system prompt + conversation history + user message
4. Return `{ success: true, data: { reply: "..." } }`

**Response:**
```json
{
  "success": true,
  "data": {
    "reply": "You currently have 12 available units of O+ blood. This makes O+ your second-highest stock after A+ (15 units)."
  }
}
```

---

### 5.2 GET `/api/ai/predict-shortage`

**Auth:** `isAuthenticated`

**Controller Logic:**
1. Get current available stock per blood group:
   ```js
   BloodSpecimen.aggregate([
     { $match: { status: 'available' } },
     { $group: { _id: '$bloodGroup', available: { $sum: 1 } } }
   ])
   ```
2. Get 30-day usage trend (specimens used in last 30 days):
   ```js
   BloodSpecimen.aggregate([
     { $match: { status: 'used', updatedAt: { $gte: thirtyDaysAgo } } },
     { $group: { _id: '$bloodGroup', usedLast30Days: { $sum: 1 } } }
   ])
   ```
3. Get pending requests by blood group:
   ```js
   BloodRequest.aggregate([
     { $match: { status: 'pending' } },
     { $group: { _id: '$bloodGroup', pendingUnits: { $sum: '$quantity' } } }
   ])
   ```
4. Build prompt with this data and ask Gemini:
   ```
   You are a blood bank inventory analyst. Given the following data, predict which
   blood groups will hit critical stock (< 3 units) within the next 7 days.
   
   Current stock: {stockData}
   Usage over last 30 days: {usageData}  
   Pending requests: {pendingData}
   
   For each at-risk blood group, provide:
   - bloodGroup: the group code
   - currentStock: current available units
   - dailyBurnRate: estimated daily usage
   - daysUntilCritical: estimated days until stock < 3
   - riskLevel: "critical" | "warning" | "safe"
   - recommendation: one-line action recommendation
   
   Return ONLY a JSON array. No markdown, no explanation.
   ```
5. Parse Gemini response → validate JSON → return

**Response:**
```json
{
  "success": true,
  "data": {
    "predictions": [
      {
        "bloodGroup": "AB-",
        "currentStock": 4,
        "dailyBurnRate": 0.8,
        "daysUntilCritical": 1,
        "riskLevel": "critical",
        "recommendation": "Immediately contact AB- donors and check partner blood banks."
      }
    ],
    "generatedAt": "2026-04-19T14:00:00Z"
  }
}
```

---

### 5.3 POST `/api/ai/rank-donors`

**Auth:** `isAuthenticated`

**Request Body:**
```json
{
  "emergencyId": "ObjectId_string",
  "bloodGroup": "O+",
  "unitsNeeded": 3
}
```

**Controller Logic:**
1. Find the `EmergencyRequest` by ID (to get context like urgency, hospital)
2. Find compatible donors:
   ```js
   // Direct match + universal compatibility
   const compatibleGroups = getCompatibleGroups(bloodGroup); // utility function
   Donor.find({ $or: [
     { Bd_Bgroup: { $in: compatibleGroups } },
     { bloodGroup: { $in: compatibleGroups } }
   ]})
   ```
3. For each donor, fetch their `DonorReward` record (totalDonations, lastDonationDate, emergencyResponses, rank)
4. Build prompt:
   ```
   You are a blood bank emergency coordinator. Rank these donors for an emergency
   {bloodGroup} blood request ({unitsNeeded} units, urgency: {urgencyLevel}).
   
   Donor data:
   {JSON.stringify(donorProfiles)}  // name, blood group, phone, donation count, last donation, reward rank
   
   Scoring criteria (weighted):
   - Blood group exact match: 40%
   - Time since last donation (longer = better, eligible > 56 days): 25%
   - Past emergency response rate: 20%  
   - Reward tier (lifesaver > legend > hero > contributor > beginner): 15%
   
   Return a JSON array of objects with:
   - donorId, donorName, donorPhone, bloodGroup, score (0-100),
     reasoning (one sentence), lastDonation, isEligible (true if > 56 days since last donation)
   
   Sort by score descending. Return top 20 max. Only valid JSON, no markdown.
   ```
5. Parse & return

**Response:**
```json
{
  "success": true,
  "data": {
    "rankedDonors": [
      {
        "donorId": "...",
        "donorName": "Rahul Sharma",
        "donorPhone": "9876543210",
        "bloodGroup": "O+",
        "score": 92,
        "reasoning": "Exact blood group match, last donated 78 days ago, legend-tier donor with 3 past emergency responses.",
        "lastDonation": "2026-02-01",
        "isEligible": true
      }
    ],
    "emergencyContext": {
      "bloodGroup": "O+",
      "unitsNeeded": 3,
      "urgencyLevel": "critical",
      "hospitalName": "City General Hospital"
    }
  }
}
```

---

### 5.4 POST `/api/ai/interpret-result`

**Auth:** `isAuthenticated`

**Request Body:**
```json
{
  "orderId": "ObjectId_string"
}
```

**Controller Logic:**
1. Fetch `LabOrder.findById(orderId).populate('testId')`
2. Extract `resultData`, `testId.name`, `testId.resultFields` (includes `normalMin`, `normalMax`, `unit`)
3. Build prompt:
   ```
   You are a clinical laboratory AI assistant. Interpret the following lab test result
   for a healthcare professional.
   
   Test: {testName}
   Patient: {patientName}, Age: {patientAge}, Gender: {patientGender}
   
   Results:
   {resultFields.map(f => `${f.fieldLabel}: ${resultData[f.fieldName]} ${f.unit} (Normal: ${f.normalMin}-${f.normalMax})`).join('\n')}
   
   Provide a 2-3 sentence plain-English clinical summary. Flag any abnormal values
   explicitly with ⚠️. Do NOT provide diagnosis; only summarize the findings and
   suggest follow-up if warranted. Be professional and concise.
   ```
4. Return `{ success: true, data: { interpretation: "...", testName: "...", orderId: "..." } }`

**Response:**
```json
{
  "success": true,
  "data": {
    "interpretation": "The Complete Blood Count shows hemoglobin at 10.2 g/dL ⚠️ (below normal range of 12-17 g/dL), suggesting mild anemia. All other parameters including WBC, RBC, and platelet counts are within normal limits. A follow-up iron studies panel is recommended to determine the cause of anemia.",
    "testName": "Complete Blood Count (CBC)",
    "orderId": "..."
  }
}
```

---

### 5.5 POST `/api/ai/generate-outreach`

**Auth:** `isAuthenticated`

**Request Body:**
```json
{
  "bloodGroup": "AB-",
  "currentStock": 4,
  "urgencyNote": "Stock critically low, expected shortage within 2 days"
}
```

**Controller Logic:**
1. Query donors of matching blood group:
   ```js
   Donor.find({ $or: [
     { Bd_Bgroup: bloodGroup },
     { bloodGroup: bloodGroup }
   ]}).limit(50)
   ```
2. For each donor, build individual prompt:
   ```
   Generate a personalized, warm SMS message (under 160 characters) urging this blood
   donor to donate. Include their name and blood group.
   
   Donor: {Bd_Name || name}
   Blood Group: {bloodGroup}
   Current stock situation: {urgencyNote}
   Blood bank name: LabLink Blood Bank
   
   Tone: Urgent but respectful. Include a call-to-action.
   Return ONLY the SMS text, nothing else.
   ```
3. Batch donors in groups of 5 to avoid rate limits → call Gemini for each batch
4. Return array of `{ donorId, donorName, donorPhone, message }`

**Response:**
```json
{
  "success": true,
  "data": {
    "messages": [
      {
        "donorId": "...",
        "donorName": "Priya Patel",
        "donorPhone": "9876543210",
        "message": "Hi Priya! LabLink urgently needs AB- blood. As a valued AB- donor, your donation can save lives today. Visit us at your earliest. 🩸"
      }
    ],
    "totalGenerated": 12,
    "bloodGroup": "AB-"
  }
}
```

---

## 6. Frontend Component Specifications

### 6.1 `AICopilotWidget.jsx` — Floating Chat Widget

**Location:** `blood-bank-app/src/components/shared/AICopilotWidget.jsx`

**Behavior:**
- Fixed position: bottom-right corner of the viewport (`position: fixed; bottom: 24px; right: 24px;`)
- Default state: collapsed as a **glowing circular FAB** (60×60px) with a sparkle/bot icon
- On click: expands into a **400×520px chat panel** with glassmorphism styling
- Panel contains:
  - Header bar with "LabLink AI Copilot" title + close button
  - Scrollable message area with chat bubbles (user = right-aligned blue, AI = left-aligned gray)
  - Input field with send button at the bottom
- Maintains `conversationHistory` in component state (up to last 10 messages)
- Calls `aiAPI.copilot({ message, conversationHistory })` on send
- Shows typing indicator (3 animated dots) while awaiting response
- Error toast on failure (does not crash widget)

**Design tokens:**
- Background: `rgba(255, 255, 255, 0.85)` with `backdrop-filter: blur(20px)` (glassmorphism)
- FAB gradient: `linear-gradient(135deg, #6366f1, #8b5cf6)` (indigo-to-violet)
- Border radius: `24px` for panel, full circle for FAB
- Shadow: `0 20px 60px rgba(0,0,0,0.15)`
- Animations: `scale` on FAB hover, `slideUp` on panel open

### 6.2 `DashboardPage.jsx` Modifications

**Shortage Alert Banner** (inserted after the "Key Metrics" section, before "Activity & Alerts"):

- On mount: call `aiAPI.predictShortage()` 
- If predictions exist with `riskLevel === "critical"` or `"warning"`:
  - Render a premium banner with gradient `from-rose-500/20 via-amber-500/15 to-orange-500/20`
  - Icon: `Brain` from lucide-react (representing AI)
  - Title: "🤖 AI Shortage Prediction"
  - List each at-risk blood group with badge showing days until critical
  - Each item shows: blood group, current stock, estimated daily burn rate, days until critical, recommendation
  - "Powered by Gemini AI" subtle footer text
- If no predictions or all safe: don't render banner

**AICopilotWidget** (rendered at the bottom of the JSX, outside the main content div):
```jsx
<AICopilotWidget />
```

### 6.3 `EmergencySOSPageNew.jsx` Modifications

**"AI Rank Donors" Button** (added to each active emergency card):
- Button styled: gradient `from-violet-500 to-purple-600`, text "🤖 AI Rank Donors"
- On click: call `aiAPI.rankDonors({ emergencyId, bloodGroup, unitsNeeded })`
- Show loading spinner while waiting
- On response: render a **ranked donor panel** below the emergency card:
  - Table/list with columns: Rank, Donor Name, Blood Group, Score, Phone, Eligibility, Reasoning
  - Score shown as a circular progress indicator with color (green ≥ 70, yellow ≥ 40, red < 40)
  - "Call" button next to each phone number (tel: link)
  - Collapsible per emergency

---

## 7. State Management & Data Flow

```
User action (chat / page load / button click)
    │
    ▼
Frontend Service (aiService.js → api.js Axios instance)
    │
    ▼ POST/GET to /api/ai/*
    │
Backend Route (ai.routes.js)
    │
    ▼ isAuthenticated middleware
    │
aiController.js
    │
    ├──► Mongoose queries (read-only aggregations)
    │       │
    │       ▼
    │    MongoDB (existing collections, no writes)
    │
    └──► Gemini SDK call
            │
            ▼
         Gemini 1.5 Flash API
            │
            ▼
         Parse response → validate → return JSON
```

**Key data flow rules:**
1. All DB reads are **aggregations or read-only queries** — no writes to existing collections
2. PII sent to Gemini is minimal: donor names + phone only for outreach (necessary for personalization); copilot uses only aggregate stats
3. Conversation history for copilot lives **in React component state** (ephemeral, not persisted)
4. Shortage predictions are **not cached** — fresh on every dashboard load (< 5s total)

---

## 8. Backend File: `aiController.js` — Detailed Structure

```js
// blood-bank-backend/controllers/aiController.js

const { GoogleGenerativeAI } = require('@google/generative-ai');
const Donor = require('../models/Donor');
const BloodSpecimen = require('../models/BloodSpecimen');
const EmergencyRequest = require('../models/EmergencyRequest');
const BloodRequest = require('../models/BloodRequest');
const LabOrder = require('../models/LabOrder');
const DonorReward = require('../models/DonorReward');

// Initialize Gemini
const genAI = new GoogleGenerativeAI(process.env.GEMINI_API_KEY);
const model = genAI.getGenerativeModel({ 
  model: 'gemini-1.5-flash',
  generationConfig: { maxOutputTokens: 512 }
});

// Rate limiter (in-memory)
const rateLimiter = new Map(); // userId -> { count, resetTime }
const RATE_LIMIT = 30; // per minute

function checkRateLimit(userId) { /* ... returns true if allowed */ }

// Blood compatibility map
function getCompatibleDonorGroups(recipientGroup) {
  const map = {
    'A+': ['A+', 'A-', 'O+', 'O-'],
    'A-': ['A-', 'O-'],
    'B+': ['B+', 'B-', 'O+', 'O-'],
    'B-': ['B-', 'O-'],
    'AB+': ['A+', 'A-', 'B+', 'B-', 'AB+', 'AB-', 'O+', 'O-'],
    'AB-': ['A-', 'B-', 'AB-', 'O-'],
    'O+': ['O+', 'O-'],
    'O-': ['O-']
  };
  return map[recipientGroup] || [];
}

exports.copilot       = async (req, res) => { /* ... */ };
exports.predictShortage = async (req, res) => { /* ... */ };
exports.rankDonors    = async (req, res) => { /* ... */ };
exports.interpretResult = async (req, res) => { /* ... */ };
exports.generateOutreach = async (req, res) => { /* ... */ };

module.exports = exports;
```

---

## 9. Backend File: `ai.routes.js` — Route Registration

```js
// blood-bank-backend/routes/ai.routes.js

const express = require('express');
const router = express.Router();
const {
  copilot,
  predictShortage,
  rankDonors,
  interpretResult,
  generateOutreach
} = require('../controllers/aiController');
const isAuthenticated = require('../middleware/isAuthenticated');

// All AI routes require admin authentication
router.post('/copilot', isAuthenticated, copilot);
router.get('/predict-shortage', isAuthenticated, predictShortage);
router.post('/rank-donors', isAuthenticated, rankDonors);
router.post('/interpret-result', isAuthenticated, interpretResult);
router.post('/generate-outreach', isAuthenticated, generateOutreach);

module.exports = router;
```

---

## 10. Frontend File: `aiService.js` — API Calls

```js
// blood-bank-app/src/services/aiService.js

import API from './api';

export const aiAPI = {
  copilot: (data) => API.post('/ai/copilot', data),
  predictShortage: () => API.get('/ai/predict-shortage'),
  rankDonors: (data) => API.post('/ai/rank-donors', data),
  interpretResult: (data) => API.post('/ai/interpret-result', data),
  generateOutreach: (data) => API.post('/ai/generate-outreach', data),
};
```

This will also be re-exported from `api.js` by adding:
```js
// Add to blood-bank-app/src/services/api.js (at the end, before export default)
export { aiAPI } from './aiService';
```

---

## 11. `.env` Addition

```env
# Add to blood-bank-backend/.env
GEMINI_API_KEY=your_gemini_api_key_here
```

---

## 12. `server.js` Modification

Add one line after the Patient routes (line 77):

```js
// AI Features routes (Gemini-powered)
app.use('/api/ai', require('./routes/ai.routes'));
```

---

## 13. Error Handling Strategy

Every AI controller function follows this pattern:

```js
exports.featureName = async (req, res) => {
  try {
    // 1. Rate limit check
    if (!checkRateLimit(req.user._id)) {
      return res.status(429).json({
        success: false,
        message: 'AI rate limit exceeded. Please wait a moment.'
      });
    }

    // 2. Validate input
    // ...

    // 3. DB queries (with Promise.all for parallel execution)
    // ...

    // 4. Build prompt & call Gemini
    const result = await model.generateContent(prompt);
    const responseText = result.response.text();

    // 5. Parse & validate AI response
    // For JSON endpoints: try/catch JSON.parse with fallback
    // ...

    // 6. Return success
    res.json({ success: true, data: { /* ... */ } });

  } catch (error) {
    console.error(`AI ${featureName} error:`, error);
    
    // Differentiate Gemini errors from DB errors
    if (error.message?.includes('API key') || error.message?.includes('quota')) {
      return res.status(503).json({
        success: false,
        message: 'AI service temporarily unavailable. Please try again later.'
      });
    }
    
    res.status(500).json({
      success: false,
      message: error.message || 'AI processing failed'
    });
  }
};
```

---

## 14. Gemini Prompt Safety

All prompts include these guardrails:
1. **System instruction prefix** clarifying the AI's role and constraints
2. **Data-grounded responses only** — copilot explicitly told to refuse if data isn't available
3. **No diagnosis** — lab interpreter provides summary, not medical advice
4. **JSON-only mode** for structured endpoints — prompts end with "Return ONLY valid JSON, no markdown"
5. **Token limits** — `maxOutputTokens: 512` for all calls (256 for outreach SMS)

---

## 15. Verification Plan

### Automated Tests
```bash
# 1. Install new dependency
cd blood-bank-backend && npm install @google/generative-ai

# 2. Start backend
npm run dev

# 3. Test each endpoint with curl (requires valid JWT + GEMINI_API_KEY)
# Copilot
curl -X POST http://localhost:5000/api/ai/copilot \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"message": "How many donors do we have?", "conversationHistory": []}'

# Predict Shortage
curl http://localhost:5000/api/ai/predict-shortage \
  -H "Authorization: Bearer <token>"

# Rank Donors
curl -X POST http://localhost:5000/api/ai/rank-donors \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"emergencyId": "<id>", "bloodGroup": "O+", "unitsNeeded": 3}'

# Interpret Result
curl -X POST http://localhost:5000/api/ai/interpret-result \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"orderId": "<id>"}'

# Generate Outreach
curl -X POST http://localhost:5000/api/ai/generate-outreach \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"bloodGroup": "AB-", "currentStock": 4, "urgencyNote": "Critical shortage in 2 days"}'
```

### Manual / Browser Verification
1. Open Dashboard → verify AI Shortage Banner appears (or hidden if stock is healthy)
2. Click the floating copilot FAB → type a question → verify response appears
3. Navigate to Emergency SOS → click "AI Rank Donors" on an active emergency → verify donor ranking table
4. Submit a lab result as technician → verify AI interpretation appears
5. Trigger outreach generation for a low-stock group → verify SMS messages are returned

---

## 16. Implementation Order (Recommended)

| Step | Task | Est. Time |
|------|------|-----------|
| 1 | Install `@google/generative-ai`, add `GEMINI_API_KEY` to `.env` | 2 min |
| 2 | Create `aiController.js` with all 5 handler functions | 30 min |
| 3 | Create `ai.routes.js` and register in `server.js` | 5 min |
| 4 | Create `aiService.js` and update `api.js` | 5 min |
| 5 | Create `AICopilotWidget.jsx` with glassmorphism chat UI | 25 min |
| 6 | Modify `DashboardPage.jsx` (copilot + shortage banner) | 15 min |
| 7 | Modify `EmergencySOSPageNew.jsx` (AI donor ranking) | 15 min |
| 8 | Testing & integration verification | 15 min |

**Total estimated: ~2 hours**

---

*End of Technical Specification*
