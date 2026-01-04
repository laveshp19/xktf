# Email Campaign Management System - Implementation Plan

## 📋 Table of Contents

1. [Overview](#overview)
2. [Architecture & Design Decisions](#architecture--design-decisions)
3. [Frontend Implementation](#frontend-implementation)
4. [Backend Implementation](#backend-implementation)
5. [API Specifications](#api-specifications)
6. [Data Models](#data-models)
7. [Security Considerations](#security-considerations)
8. [UX/UI Enhancements](#uxui-enhancements)
9. [Performance Optimizations](#performance-optimizations)
10. [Testing Strategy](#testing-strategy)
11. [Deployment Checklist](#deployment-checklist)

---

## Overview

### Feature Summary

Build a comprehensive email campaign management system within the admin panel that allows:

- CSV import of user data from Whop
- User selection (bulk/individual)
- Email composition with rich text editor
- Email sending via SendGrid
- Draft management
- Campaign history tracking

### Key Requirements

✅ Admin-only access  
✅ CSV upload & parsing  
✅ User table display (Whop-like UI)  
✅ Multi-select functionality  
✅ Rich text email editor  
✅ Send/Save as Draft  
✅ Pagination, Search, Filter  
✅ Responsive design

---

## Architecture & Design Decisions

### 1. Page Structure Decision

**Recommendation:** Create a separate dedicated page `/admin/email-campaigns` instead of adding a tab to AdminSettings.

**Rationale:**

- Email campaigns is a feature-rich module that deserves its own space
- Easier to maintain and scale
- Better URL structure for bookmarking/sharing
- Follows existing pattern (AdminBlogs, AdminCompanies are separate pages)
- AdminSettings can remain focused on user/role management

**Alternative (if tabs preferred):** Add tabbed interface to AdminSettings similar to modern admin panels.

### 2. CSV Processing Strategy

**Client-side parsing** for immediate feedback, then send parsed data to backend.

**Benefits:**

- Instant validation and preview
- Reduced server load
- Better UX (immediate feedback)
- Backend receives clean, validated data

### 3. Email Sending Strategy

**Asynchronous job queue** for bulk emails (recommended for production).

**Phase 1 (MVP):** Synchronous sending with progress tracking  
**Phase 2 (Enhancement):** Background job queue (Bull/BullMQ with Redis)

### 4. Data Storage

- **Uploaded CSV data:** Store in MongoDB temporarily (TTL: 30 days)
- **Email drafts:** Store in MongoDB
- **Campaign history:** Store in MongoDB with metadata
- **Email logs:** Store delivery status, errors, etc.

---

## Frontend Implementation

### File Structure

```
frontend/src/
├── pages/
│   └── admin/
│       └── EmailCampaigns.jsx          # Main page component
├── components/
│   ├── admin/
│   │   └── email/
│   │       ├── CSVUploader.jsx          # CSV upload component
│   │       ├── UserTable.jsx            # User data table
│   │       ├── EmailComposer.jsx        # Email composition form
│   │       ├── DraftManager.jsx          # Draft list/management
│   │       └── CampaignHistory.jsx      # Sent campaigns history
│   └── shared/
│       └── EmailTemplateSelector.jsx    # Template selection (optional)
├── controllers/
│   └── emailCampaignController.js       # API calls
└── redux/
    └── slices/
        └── emailCampaignSlice.js        # State management (optional)
```

### Component Breakdown

#### 1. EmailCampaigns.jsx (Main Page)

**Location:** `frontend/src/pages/admin/EmailCampaigns.jsx`

**Features:**

- Tabbed interface: "Compose", "Drafts", "History"
- State management for current view
- Integration of all sub-components

**State:**

```javascript
{
  activeTab: 'compose' | 'drafts' | 'history',
  uploadedUsers: [],
  selectedUsers: [],
  currentDraft: null,
  campaigns: []
}
```

#### 2. CSVUploader.jsx

**Location:** `frontend/src/components/admin/email/CSVUploader.jsx`

**Features:**

- Drag & drop file upload
- CSV validation (file type, structure)
- Client-side CSV parsing using `papaparse` (needs installation)
- Preview first 5 rows
- Error handling & display

**Dependencies to add:**

```bash
npm install papaparse
```

**Props:**

```javascript
{
  onUploadSuccess: (users) => void,
  onUploadError: (error) => void,
  maxFileSize?: number // default: 10MB
}
```

**CSV Column Mapping:**
Map Whop CSV columns to internal structure:

- `Email` → email (required)
- `Name` → name
- `Whop ID` → whopId
- `Plan` → plan
- `Subscription status` → status
- `Joined at` → joinedAt
- etc.

#### 3. UserTable.jsx

**Location:** `frontend/src/components/admin/email/UserTable.jsx`

**Features:**

- Display users in table format (similar to Whop UI)
- Checkbox selection (individual + select all)
- Pagination (client-side or server-side)
- Search/filter functionality
- Sortable columns
- Responsive design (mobile cards)

**Columns to Display:**

- Checkbox (selection)
- Name
- Email
- Product/Plan
- Status
- Total Spend
- Joined At
- Actions (optional: view details)

**Props:**

```javascript
{
  users: User[],
  selectedUsers: string[], // user IDs
  onSelectionChange: (selectedIds: string[]) => void,
  onUserClick?: (user: User) => void,
  pagination?: {
    currentPage: number,
    totalPages: number,
    itemsPerPage: number,
    onPageChange: (page: number) => void
  },
  searchQuery?: string,
  onSearchChange?: (query: string) => void
}
```

#### 4. EmailComposer.jsx

**Location:** `frontend/src/components/admin/email/EmailComposer.jsx`

**Features:**

- Subject input
- Rich text editor (reuse `RichTextEditor` component)
- Template selector (optional)
- Recipient count display
- Send / Save as Draft buttons
- Validation

**Props:**

```javascript
{
  selectedUsers: User[],
  onSend: (emailData) => Promise<void>,
  onSaveDraft: (emailData) => Promise<void>,
  initialDraft?: Draft,
  isLoading?: boolean
}
```

**Form State:**

```javascript
{
  subject: string,
  content: string, // HTML from RichTextEditor
  templateId?: string,
  recipientCount: number
}
```

#### 5. DraftManager.jsx

**Location:** `frontend/src/components/admin/email/DraftManager.jsx`

**Features:**

- List of saved drafts
- Edit/Delete/Resume draft
- Draft metadata (created date, recipient count, etc.)

#### 6. CampaignHistory.jsx

**Location:** `frontend/src/components/admin/email/CampaignHistory.jsx`

**Features:**

- List of sent campaigns
- Campaign details (subject, sent date, recipient count, status)
- View campaign details
- Resend capability (optional)

### Routing

**Add to:** `frontend/src/routes/Router.jsx`

```javascript
<Route
  path="/admin/email-campaigns"
  element={
    <ProtectedRoute role="admin">
      <EmailCampaigns />
    </ProtectedRoute>
  }
/>
```

### API Controller

**Location:** `frontend/src/controllers/emailCampaignController.js`

**Functions:**

```javascript
// CSV Upload & User Management
export async function uploadCSV(file: File): Promise<{ users: User[] }>
export async function getUploadedUsers(params: { page, limit, search }): Promise<PaginatedResponse>

// Email Operations
export async function sendEmail(emailData: EmailData): Promise<{ campaignId: string }>
export async function saveDraft(draftData: DraftData): Promise<{ draftId: string }>
export async function getDrafts(): Promise<Draft[]>
export async function getDraftById(draftId: string): Promise<Draft>
export async function deleteDraft(draftId: string): Promise<void>
export async function updateDraft(draftId: string, draftData: DraftData): Promise<Draft>

// Campaign History
export async function getCampaigns(params: { page, limit }): Promise<PaginatedResponse>
export async function getCampaignById(campaignId: string): Promise<Campaign>
```

---

## Backend Implementation

### File Structure

```
backend/
├── controllers/
│   └── emailCampaign.controller.js
├── models/
│   ├── emailCampaign.model.js
│   ├── emailDraft.model.js
│   └── uploadedUser.model.js
├── routes/
│   └── api/
│       └── admin/
│           └── emailCampaign.routes.js
├── helpers/
│   └── email.helper.js (update existing)
└── services/
    └── sendgrid.service.js (new)
```

### Models

#### 1. UploadedUser Model

**Location:** `backend/models/uploadedUser.model.js`

```javascript
{
  email: { type: String, required: true, index: true },
  name: String,
  whopId: String,
  plan: String,
  status: String,
  totalSpend: Number,
  joinedAt: Date,
  country: String,
  state: String,
  city: String,
  discordUsername: String,
  discordId: String,
  telegramId: String,
  phoneNumber: String,
  // Metadata
  uploadedBy: { type: ObjectId, ref: 'User', required: true },
  uploadedAt: { type: Date, default: Date.now },
  expiresAt: { type: Date, default: () => new Date(Date.now() + 30 * 24 * 60 * 60 * 1000) }, // 30 days TTL
  csvBatchId: String // Group users from same CSV upload
}
```

**Indexes:**

- `email` (for search)
- `uploadedBy` + `uploadedAt` (for user's uploads)
- `expiresAt` (for TTL cleanup)

#### 2. EmailDraft Model

**Location:** `backend/models/emailDraft.model.js`

```javascript
{
  subject: { type: String, required: true },
  content: { type: String, required: true }, // HTML
  recipientIds: [{ type: ObjectId, ref: 'UploadedUser' }],
  recipientEmails: [String], // Fallback if user not in DB
  recipientCount: { type: Number, required: true },
  templateId: String, // Optional
  createdBy: { type: ObjectId, ref: 'User', required: true },
  createdAt: { type: Date, default: Date.now },
  updatedAt: { type: Date, default: Date.now }
}
```

#### 3. EmailCampaign Model

**Location:** `backend/models/emailCampaign.model.js`

```javascript
{
  subject: { type: String, required: true },
  content: { type: String, required: true }, // HTML
  recipientIds: [{ type: ObjectId, ref: 'UploadedUser' }],
  recipientEmails: [String],
  recipientCount: { type: Number, required: true },
  sentCount: { type: Number, default: 0 },
  failedCount: { type: Number, default: 0 },
  status: {
    type: String,
    enum: ['pending', 'sending', 'completed', 'failed', 'partially_failed'],
    default: 'pending'
  },
  sentBy: { type: ObjectId, ref: 'User', required: true },
  sentAt: { type: Date, default: Date.now },
  completedAt: Date,
  // SendGrid response data
  sendGridBatchId: String,
  errors: [{
    email: String,
    error: String,
    timestamp: Date
  }],
  // Metadata
  templateId: String,
  createdAt: { type: Date, default: Date.now }
}
```

### Controllers

#### emailCampaign.controller.js

**Functions:**

1. **uploadCSV**

   - Accept CSV file via multer
   - Parse CSV (use `csv-parser` or `papaparse` on backend)
   - Validate data
   - Store users in UploadedUser collection
   - Return parsed users

2. **getUploadedUsers**

   - Paginated list
   - Search by name/email
   - Filter by status, plan, etc.
   - Sort options

3. **sendEmail**

   - Validate email data
   - Create campaign record
   - Send emails via SendGrid (batch or individual)
   - Update campaign status
   - Handle errors

4. **saveDraft**

   - Save/update draft
   - Return draft ID

5. **getDrafts**

   - List user's drafts

6. **getCampaigns**
   - List sent campaigns with pagination

### SendGrid Service

**Location:** `backend/services/sendgrid.service.js`

**Functions:**

```javascript
// Initialize SendGrid
init(apiKey: string)

// Send single email
sendEmail(emailData: {
  to: string,
  subject: string,
  html: string,
  from?: { email: string, name: string }
}): Promise<SendGridResponse>

// Send batch emails
sendBatchEmails(emails: Array<{
  to: string,
  subject: string,
  html: string
}>): Promise<SendGridResponse[]>

// Validate email
validateEmail(email: string): boolean
```

**Configuration:**

- Store SendGrid API key in environment variables
- Configure sender email/name
- Set up webhook for delivery tracking (optional, Phase 2)

---

## API Specifications

### Base URL

`/api/admin/email-campaigns`

### Endpoints

#### 1. Upload CSV

**POST** `/upload-csv`

**Request:**

- Content-Type: `multipart/form-data`
- Body: `file` (CSV file)

**Response:**

```json
{
  "success": true,
  "data": {
    "users": [
      {
        "id": "user_id",
        "email": "user@example.com",
        "name": "User Name",
        "whopId": "mem_xxx",
        "plan": "plan_xxx",
        "status": "completed",
        "totalSpend": 0.0,
        "joinedAt": "2024-09-04T14:16:26.000Z"
      }
    ],
    "totalImported": 259,
    "batchId": "batch_xxx"
  }
}
```

#### 2. Get Uploaded Users

**GET** `/users`

**Query Parameters:**

- `page` (number, default: 1)
- `limit` (number, default: 20)
- `search` (string, optional) - search by name/email
- `status` (string, optional) - filter by subscription status
- `plan` (string, optional) - filter by plan
- `sortBy` (string, default: "joinedAt")
- `sortOrder` ("asc" | "desc", default: "desc")

**Response:**

```json
{
  "success": true,
  "data": {
    "users": [...],
    "pagination": {
      "currentPage": 1,
      "totalPages": 13,
      "totalItems": 259,
      "itemsPerPage": 20
    }
  }
}
```

#### 3. Send Email

**POST** `/send`

**Request:**

```json
{
  "subject": "Email Subject",
  "content": "<html>Email content</html>",
  "recipientIds": ["user_id_1", "user_id_2"],
  "recipientEmails": ["email1@example.com"], // Optional fallback
  "templateId": "template_xxx" // Optional
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "campaignId": "campaign_xxx",
    "status": "pending",
    "recipientCount": 150
  }
}
```

#### 4. Save Draft

**POST** `/drafts` or **PUT** `/drafts/:draftId`

**Request:**

```json
{
  "subject": "Email Subject",
  "content": "<html>Email content</html>",
  "recipientIds": ["user_id_1"],
  "recipientEmails": [],
  "templateId": "template_xxx"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "draftId": "draft_xxx",
    "createdAt": "2025-01-15T10:00:00.000Z"
  }
}
```

#### 5. Get Drafts

**GET** `/drafts`

**Response:**

```json
{
  "success": true,
  "data": {
    "drafts": [
      {
        "id": "draft_xxx",
        "subject": "Draft Subject",
        "recipientCount": 50,
        "createdAt": "2025-01-15T10:00:00.000Z",
        "updatedAt": "2025-01-15T10:00:00.000Z"
      }
    ]
  }
}
```

#### 6. Get Draft by ID

**GET** `/drafts/:draftId`

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "draft_xxx",
    "subject": "Draft Subject",
    "content": "<html>...</html>",
    "recipientIds": [...],
    "recipientEmails": [...],
    "recipientCount": 50,
    "createdAt": "2025-01-15T10:00:00.000Z",
    "updatedAt": "2025-01-15T10:00:00.000Z"
  }
}
```

#### 7. Delete Draft

**DELETE** `/drafts/:draftId`

**Response:**

```json
{
  "success": true,
  "message": "Draft deleted successfully"
}
```

#### 8. Get Campaigns

**GET** `/campaigns`

**Query Parameters:**

- `page` (number, default: 1)
- `limit` (number, default: 20)

**Response:**

```json
{
  "success": true,
  "data": {
    "campaigns": [
      {
        "id": "campaign_xxx",
        "subject": "Campaign Subject",
        "recipientCount": 150,
        "sentCount": 148,
        "failedCount": 2,
        "status": "completed",
        "sentAt": "2025-01-15T10:00:00.000Z",
        "completedAt": "2025-01-15T10:05:00.000Z"
      }
    ],
    "pagination": {
      "currentPage": 1,
      "totalPages": 5,
      "totalItems": 100,
      "itemsPerPage": 20
    }
  }
}
```

#### 9. Get Campaign by ID

**GET** `/campaigns/:campaignId`

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "campaign_xxx",
    "subject": "Campaign Subject",
    "content": "<html>...</html>",
    "recipientCount": 150,
    "sentCount": 148,
    "failedCount": 2,
    "status": "completed",
    "errors": [
      {
        "email": "invalid@example.com",
        "error": "Invalid email address",
        "timestamp": "2025-01-15T10:02:00.000Z"
      }
    ],
    "sentAt": "2025-01-15T10:00:00.000Z",
    "completedAt": "2025-01-15T10:05:00.000Z"
  }
}
```

### Error Responses

All endpoints return errors in this format:

```json
{
  "success": false,
  "error": "Error message",
  "code": "ERROR_CODE" // Optional
}
```

**HTTP Status Codes:**

- `200` - Success
- `400` - Bad Request (validation errors)
- `401` - Unauthorized
- `403` - Forbidden (not admin)
- `404` - Not Found
- `500` - Internal Server Error

---

## Security Considerations

### 1. Authentication & Authorization

- ✅ All endpoints protected by `authentication.middleware.js`
- ✅ Admin-only access via `authorization.middleware.js` with role check
- ✅ Verify user role on every request

### 2. Input Validation

- ✅ Validate CSV file type and size (max 10MB recommended)
- ✅ Sanitize email content (prevent XSS)
- ✅ Validate email addresses before sending
- ✅ Rate limiting on email sending (prevent abuse)

### 3. CSV Upload Security

- ✅ Validate file extension (.csv)
- ✅ Validate MIME type
- ✅ Limit file size
- ✅ Sanitize parsed data
- ✅ Validate email format in CSV
- ✅ Prevent CSV injection attacks

### 4. Email Sending Security

- ✅ Validate recipient emails
- ✅ Prevent email header injection
- ✅ Sanitize HTML content
- ✅ Use SendGrid's built-in security features
- ✅ Implement rate limiting (e.g., max 1000 emails per hour per admin)

### 5. Data Privacy

- ✅ Store uploaded user data with TTL (auto-delete after 30 days)
- ✅ Log email sending activities
- ✅ Don't expose sensitive user data in API responses unnecessarily
- ✅ Implement data retention policies

### 6. Error Handling

- ✅ Don't expose internal errors to frontend
- ✅ Log errors server-side
- ✅ Generic error messages for users

---

## UX/UI Enhancements

### 1. Loading States

- Show loading spinners during CSV upload
- Progress indicator for email sending
- Skeleton loaders for table data

### 2. Feedback & Notifications

- Success toast on CSV upload
- Error messages for failed operations
- Confirmation dialogs for destructive actions
- Email sending progress indicator

### 3. User Experience Improvements

- **Auto-save drafts:** Save draft automatically every 30 seconds
- **Draft recovery:** Prompt to recover unsaved changes
- **Email preview:** Preview email before sending
- **Recipient validation:** Show invalid emails before sending
- **Bulk actions:** Select all, deselect all, select by filter
- **Export selected:** Export selected users to CSV (optional)

### 4. Responsive Design

- Mobile-friendly table (cards on mobile)
- Collapsible sections
- Touch-friendly buttons
- Responsive modals

### 5. Accessibility

- Keyboard navigation
- ARIA labels
- Screen reader support
- Focus management

---

## Performance Optimizations

### Frontend

1. **Virtual Scrolling:** For large user lists (1000+ users)
2. **Debounced Search:** Delay search API calls
3. **Memoization:** Memoize expensive computations
4. **Lazy Loading:** Load campaign history on demand
5. **Pagination:** Client-side pagination for uploaded users (if < 1000)

### Backend

1. **Database Indexes:** Index frequently queried fields
2. **Batch Processing:** Process emails in batches (100 at a time)
3. **Caching:** Cache frequently accessed data (Redis - Phase 2)
4. **Background Jobs:** Use job queue for email sending (Phase 2)
5. **Database Cleanup:** Scheduled job to delete expired uploaded users

### Email Sending

1. **Batch API:** Use SendGrid's batch API for bulk emails
2. **Rate Limiting:** Respect SendGrid rate limits
3. **Retry Logic:** Retry failed emails with exponential backoff
4. **Async Processing:** Don't block API response while sending emails

---

## Testing Strategy

### Frontend Tests

1. **Unit Tests:**

   - CSV parsing logic
   - User selection logic
   - Form validation

2. **Integration Tests:**

   - CSV upload flow
   - Email composition flow
   - Draft management

3. **E2E Tests:**
   - Complete email campaign flow
   - Admin access restrictions

### Backend Tests

1. **Unit Tests:**

   - CSV parsing
   - Email validation
   - SendGrid service

2. **Integration Tests:**
   - API endpoints
   - Database operations
   - Email sending (mock SendGrid)

---

## Deployment Checklist

### Pre-Deployment

- [ ] Set up SendGrid account and API key
- [ ] Configure environment variables
- [ ] Set up database indexes
- [ ] Test CSV upload with sample data
- [ ] Test email sending (test mode first)
- [ ] Verify admin access restrictions
- [ ] Load testing for bulk email sending

### Environment Variables

```env
# SendGrid Configuration
SENDGRID_API_KEY=your_api_key_here
SENDGRID_FROM_EMAIL=noreply@xktradingfloor.com
SENDGRID_FROM_NAME=XK Trading Floor

# Email Campaign Settings
MAX_EMAILS_PER_HOUR=1000
MAX_CSV_FILE_SIZE=10485760 # 10MB in bytes
UPLOADED_USER_TTL_DAYS=30
```

### Post-Deployment

- [ ] Monitor email delivery rates
- [ ] Check error logs
- [ ] Verify database cleanup jobs
- [ ] Monitor SendGrid usage/quota
- [ ] User acceptance testing

---

## Phase 2 Enhancements (Future)

### 1. Email Templates

- Pre-built email templates
- Template variables (e.g., {{name}}, {{email}})
- Template management UI

### 2. Advanced Features

- Scheduled email sending
- A/B testing
- Email analytics (open rates, click rates)
- Unsubscribe management
- Email personalization

### 3. Background Job Queue

- Bull/BullMQ with Redis
- Job status tracking
- Retry mechanisms
- Job cancellation

### 4. Webhooks

- SendGrid webhook integration
- Delivery status tracking
- Bounce/complaint handling

### 5. Advanced Filtering

- Advanced user filters (date range, country, etc.)
- Saved filter presets
- User segmentation

---

## Dependencies to Install

### Frontend

```bash
npm install papaparse  # CSV parsing
```

### Backend

```bash
npm install csv-parser  # CSV parsing (alternative to papaparse)
# @sendgrid/mail already installed
```

---

## Implementation Timeline Estimate

### Phase 1: Core Features (MVP)

- **Frontend:** 3-4 days

  - CSV upload component
  - User table with selection
  - Email composer
  - Basic routing

- **Backend:** 2-3 days

  - CSV upload endpoint
  - User management endpoints
  - Email sending endpoint
  - Draft management endpoints

- **Integration & Testing:** 1-2 days

**Total MVP:** ~6-9 days

### Phase 2: Enhancements

- Draft management UI: 1 day
- Campaign history: 1 day
- Advanced filtering: 1 day
- Polish & optimization: 1 day

**Total with Enhancements:** ~10-13 days

---

## Questions for Client Review

1. **Page Structure:** Separate page vs. tab in AdminSettings?
2. **Email Templates:** Do you want pre-built templates in Phase 1?
3. **Rate Limiting:** What's the maximum emails per hour/day?
4. **Data Retention:** How long should uploaded user data be stored?
5. **Email Personalization:** Do you need variables like {{name}} in emails?
6. **Scheduling:** Do you need scheduled email sending?
7. **Analytics:** Do you need open/click tracking?

---

## Next Steps

1. **Review this plan** with the team
2. **Approve architecture decisions** (page structure, CSV processing, etc.)
3. **Clarify requirements** (answer questions above)
4. **Set up SendGrid account** and get API key
5. **Begin frontend implementation** (CSV upload component first)
6. **Begin backend implementation** (CSV upload endpoint first)
7. **Iterative development** with testing at each step

---

**Document Version:** 1.0  
**Last Updated:** 2025-01-15  
**Author:** AI Assistant
