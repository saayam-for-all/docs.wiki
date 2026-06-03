# Welcome to the Minutes of the Meeting for Daily Scrum Call!  


**Purpose:**  
This page serves as a centralized repository for key points, updates, and action items discussed during daily scrum meetings. Its goal is to:

- Provide visibility into ongoing tasks, blockers, and progress in high-level 
- Ensure accountability and follow-through on discussed items
- Facilitate knowledge sharing among team members, including those who may have missed a meeting
- Maintain a historical record of decisions, discussions, and role assignments

This documentation supports better team collaboration, alignment, and continuous improvement in our daily operations.

<details>
<summary> Scrum Meeting - 05/03/2026 </summary>

Minutes of Meeting (MoM)

Date: May 2026 Scrum Call
Topic: MVP 1.0 Critical Workflow Review, API Integration, and Release Planning

⸻

Key Discussion Points

MVP 1.0 Release Planning

* Discussion on improving demo quality and review process.
* Product Managers and Business Analysts were asked to provide realistic ETAs for their assigned work.
* Team discussed the possibility of reassessing the current MVP 1.0 target release date of July 4 based on remaining dependencies and blockers.

⸻


Rao clarified P0 priority items:

P0

* Features without which application usage cannot progress.
* Must be completed before MVP release.

Krishna requested identification of tasks that can realistically be completed within the next 1–2 weeks.

⸻

Critical User Workflow Review

Rao walked through the application’s most important end-to-end beneficiary workflow.

1. Sign In / Sign Up

Priority: P0

Status:

* Working successfully.

⸻

2. Create Help Request

Priority: P0

Status:

* Working successfully.

⸻

3. Beneficiary Dashboard - My Requests API

Discussion focused on request visibility after creation.

Current Status:

* Rashmi confirmed that “All Requests” API integration is complete.
* Rao clarified that this functionality currently serves Admin/Super Admin dashboards.

Priority Requirement:

* Beneficiary users must be able to view their own requests through the My Requests dashboard.
* This is considered part of the critical user workflow and should be prioritized.

⸻

4. Dashboard Real Data Integration

Rao requested all dashboard tabs be connected to real backend data.

Goal:

* Eliminate mock/sample data.
* Allow full end-to-end testing and validation.

⸻

5. QA Readiness

Once real data is available:

* Team members will perform QA testing.
* Feedback and usability improvements will be identified from real workflows.

⸻

6. Request Visibility Timing

Krishna asked about expected delay between request submission and dashboard visibility.

Requirement:

* Newly created requests should appear almost immediately in the user’s dashboard.

⸻

Live Testing Session

Request Creation Test #1

Description Entered:
“Relocation assistance”

Results:

* Request successfully created.
* Beneficiary Dashboard displayed the request.
* GenAI-generated category suggestion was reviewed.

Feedback:

* Rao suggested that “Move-in Help” would be a more accurate category recommendation than the category currently suggested. Mentioned that GenAI can be improved.

⸻

Request Creation Test #2

Description Entered:
“Need critical medicines to be delivered to my home”

Purpose:

* Verify category prediction.
* Verify subject generation.
* Verify dashboard visibility.

Observed Issue:

* Generated subject line did not appear correctly.
* Request defaulted to General category.

Discussion:

* Issue may have occurred because multiple requests were submitted consecutively from the same page without refreshing the flow.
* Requires investigation.


⸻

Create Request for Another Person

Workflow Review

Rao tested creation of a help request on behalf of another beneficiary.

Backend Requirement

Volunteer Microservice should:

1. Check whether beneficiary already exists.
2. If beneficiary does not exist:
    * Create a new user.
3. If beneficiary exists:
    * Reuse existing beneficiary record.
4. Retrieve Beneficiary ID.
5. Store request against the correct beneficiary.

Technical Dependency

Requires:

* Lambda/API lookup capability.
* User existence validation.
* Beneficiary creation workflow.

⸻

Preferred Language Requirement

When creating a request for another person:

* Preferred language should default to the language configured in the logged-in user’s profile.
* If no language is configured:
    * Default to English.

⸻

Backend Dependency Discussion

Krishna asked whether Rao’s requested changes can be completed by next week.

Response

Rashmi stated that completion is possible with backend support.

Dependencies include:

* Beneficiary Dashboard APIs.
* Create Request for Others workflow APIs.
* New beneficiary creation and storage logic.
* Beneficiary lookup functionality.

⸻

Backend Clarification Required

Krishna requested confirmation from Backend/Microservices teams regarding:

* Exact work required to support “Create Request for Others.”
* API requirements.
* Ownership and ETA.

⸻

Additional P0 Requirement

Request Details Completion

Rao identified completion of Request Details information as another P0 requirement.

Goal:

* Fully populate Request Details page using real backend data.
* Ensure request attributes and associated information are displayed correctly.

</details>

<details>
<summary> Scrum Meeting - 04/22/2026 </summary>

# Minutes of Meeting (MoM)

**Date:** April 22, 2026  
**Attendees:** Engineering Team (Frontend, Backend, Microservices, PMs)

---

## Key Discussion Points

### Login and Profile Integration
- API will be triggered immediately upon user login to fetch profile and identity data.
- System should support external identity providers such as Facebook.
- A database field is required to identify the authentication provider.
- Implementation team to ensure data consistency across systems.

---

### Profile Data Requirements
- Mandatory fields before creating any request:
  - First Name
  - Last Name
  - Email
  - Phone Number
  - Country
- Country dropdown needs to be enabled and expanded.
- Phone number to be made mandatory.

---

### API and Microservices Dependencies
- Current setup uses GET and POST APIs but lacks microservice consistency.
- Required APIs:
  - GET API to fetch uploaded documents
  - PUT API to update documents
- Missing APIs are blocking progress and need escalation.
- Business Analysts to coordinate and resolve API gaps.

---

### Document Upload and Management
- Current issue: Documents uploaded during onboarding cannot be modified later.
- Required enhancements:
  - Display previously uploaded document with view or download option
  - Allow uploading a new document
  - Retain old document until new document is verified
  - Replace old document only after validation

---

### Validation and Verification Flow
- Manual verification required for document updates.
- New document to be stored alongside the old document temporarily.
- Old document replaced only after successful verification.
- Success message to inform user that the new document will replace the old one after verification.

---

### Future Enhancements (Post MVP 1.2)
- Track document expiration date in the database.
- Notify users before document expiry.
- Add UI prompts for expiring documents.
- These are low priority and not part of MVP 1.2.

---

### UI Updates
- Identity Document Page should:
  - Display existing document details
  - Allow document download or viewing
  - Provide option to upload a replacement document
- UI changes required for clarity and usability.

---

### Volunteer Dashboard Enhancements
- Add a new tab: Volunteers
- Purpose:
  - Display users pending verification or promotion
  - Show cases where document updates require review
- Admin flow:
  - Review old and new documents
  - Approve replacement after validation

---

### File Storage and System Design
- All documents to be stored in AWS S3.
- Retrieval through APIs similar to profile picture flow.
- Reuse existing file upload logic for document uploads.
- Support multiple file uploads where required.

---

### Implementation Approach
- Follow existing patterns such as profile picture upload.
- Reuse logic across modules for efficiency.
- Standardize file upload and retrieval across all use cases.

---

## Action Items

| Owner | Task |
|------|------|
| Rashmi | Track UI changes and missing APIs; coordinate with teams |
| Virat Sharma | Update requirement document with document handling flow |
| P. Krishna | Ensure Business Analysts respond to blockers |
| Pavithra Mohankumar | Follow up on API and microservice gaps |
| Soraj Alluri and Team | Implement file upload, storage, and retrieval via S3 |
| BA Team | Coordinate implementation across file-related use cases |
| Development Team | Ensure consistency in authentication and data handling |

---

## Risks and Blockers
- Missing APIs from microservices team
- Delayed responses from API owners
- Inconsistent implementation across modules

---

Advanced features such as notifications and expiry tracking will be handled in future releases.

</details>


<details>
<summary> Scrum Meeting - 04/08/2026 </summary>

# Minutes of Meeting (MoM)

**Date:** April 8, 2026  

---

## 1. Objective
- Enhance help request creation flow and overall system functionality  
- Improve category mapping accuracy and UI hierarchy  
- Align frontend, backend, and workflow engine integration  
- Prioritize real data integration and system stability  

---

## 2. Key Discussion Points

### A. Category Mapping & Accuracy
- **Issue:**
  - System fails to correctly map user input (e.g., “math tutoring”) to leaf-level category  
- **Expectation:**
  - Backend should identify correct hierarchy (Education → Tutoring → Math)  
- **Discussion:**
  - Current logic (LLM + fuzzy matching) is not fully reliable  
- **Direction:**
  - Improve LLM prompts or introduce rule-based fallback logic  
  - Optimize token usage and explore alternative search approaches  

---

### B. Category Hierarchy in UI
- **Requirement:**
  - Display structured hierarchy (parent → child → leaf)  
  - Allow selection only at leaf level  
- **Decision:**
  - Frontend to construct hierarchy if backend does not provide it  
  - Use structured UI elements (e.g., radio buttons)  
- **Note:**
  - Maintain hierarchy for fuzzy matching fallback logic  

---

### C. Help Request Creation Flow
- **Current:**
  - Request creation is functional  
- **Improvements:**
  - Remove duplicate success messages  
  - Show success confirmation only on dashboard  
  - Display unique request ID dynamically  
  - Newly created request should appear at top (sorted by updated time)  

---

### D. Dashboard Integration
- **Issue:**
  - Dashboard displays static/mock data  
- **Priority:**
  - Integrate real data via backend APIs  
- **Impact:**
  - Required before enhancing Request Details page  

---

### E. Architecture & Microservices
- **Clarification:**
  - Frontend interacts via microservices (not directly with DB)  
- **CI/CD Flow:**
-- **Branching Strategy:**
- Test → Dev → Main  
- **Requirement:**
- Maintain ~90% code coverage before merge  

---

### F. Workflow Engine (State Machine)
- **Goal:**
- Build end-to-end workflow (Start → End)  
- **Immediate Target:**
- Store request in DB  
- Update status to “Matching Volunteer”  
- **Approach:**
- Incrementally add states  
- Focus on achieving basic flow first  

---

### G. Volunteer Location Tracking
- **Features:**
- Browser-based location (with permission)  
- Fallback to profile address if denied  
- Update only if movement > 50 meters  
- **Feedback:**
- Add logging for:
  - Permission denial  
  - Fallback usage  
- Make polling frequency configurable  

---

### H. Notifications System
- **Requirement:**
- Periodic API polling for notifications  
- **Logic:**
- Use timestamp (watermark)  
- **UI:**
- Highlight new notifications  
- Maintain state after reload  

---

### I. Location Autofill Enhancement
- **Requirement:**
- Auto-fill location for “In-Person” requests  
- **Constraint:**
- Allow user override  

---

### J. Volunteer Matching (Geospatial Logic)
- **Requirement:**
- Fetch volunteers within radius  
- Support dual-radius (donut model)  
- **Future Scope:**
- Map-based tracking (Uber-like visualization)  

---

### K. API Optimization
- **Observation:**
- High API/database calls increase cost  
- **Recommendation:**
- Fetch only required data  
- Reduce redundant calls  
- Optimize read/write capacity  

---

### L. User Data Validation
- **Requirement:**
- Ensure mandatory fields before actions  
- **Fields:**
- Name, Email, Phone, Country, Address  
- **Flow:**
- Redirect user if data is incomplete  

---

### M. Social Login Integration
- **Priority:**
- Enable Google login (and others)  
- **Approach:**
- Test in separate environment  
- Migrate after validation  

---

### N. LLM-Based Q&A Feature
- **Issue:**
- Inconsistent responses  
- **Action:**
- Improve prompts  
- Enhance reliability  

---

## 3. Key Priorities
1. Replace dashboard mock data with real API integration  
2. Improve category mapping to leaf-level accuracy  
3. Implement workflow (request → matching state)  
4. Integrate notifications system  
5. Optimize API usage  
6. Enable at least one social login

</details>

<details>
<summary> Scrum Meeting - 04/01/2026 </summary>

# Minutes of Meeting (MoM)

**Date:** April 1, 2026 

---

## Topics Discussed

### MVP Progress & Release Planning
- MVP 1.1 is marked complete (Green).
- MVP 1.2 is the next release focus (Orange).
- Delay acknowledged (planned March 26 → completed March 31).
- Teams aligned to prioritize pending items for upcoming release.

---

### Collaborator Feature & Data Flow
- Collaborator page ready to be pushed to production.
- Marketing team to use production site for outreach and onboarding collaborators.
- Two collaborator onboarding paths:
  - **Manual onboarding** via Google Form (with user consent for logo & details).
  - **Self-registration** via organization profile page.
- All collaborator data stored in the **Organization Table**.
- Database team to:
  - Structure data for easy ingestion
  - Ensure consistency across both onboarding flows

---

### Business Model Clarification
- **For-profit organizations:** May be charged based on benefits received.
- **Non-profits:** Free collaboration and integration.
- Goal: Expand collaborator network globally to improve beneficiary support.

---

### Breadcrumbs & Navigation (UX Fixes)
- Breadcrumb implementation is incorrect in multiple flows.
- Required fixes:
  - Maintain navigation context (Dashboard → Request → Organization → Profile).
  - Avoid reliance on browser back button.
  - Implement breadcrumb logic using stack-based navigation.
- Action required from Frontend team.

---

### Organization Recommendation Logic
- Organization suggestions based on:
  - **Request ID + Beneficiary ID**
  - **User location (city / radius-based filtering)**
- Data sources:
  - Internal database (Data Engineering)
  - External intelligence (LLMs)
- Final output:
  - Combined, filtered organization list for frontend display

---

### Organization Attributes & Decision Factors
- Organization details to include:
  - Size (Small/Medium/Large – definitions TBD)
  - Rating (internal + external sources)
- Ratings:
  - Internal ratings built over time via feedback loops
  - External ratings retrieved via LLMs
- Used by Lead Volunteers for decision-making.

---

### Data Accuracy & Dashboard Alignment
- Current dashboards contain **fake/mock data**.
- Key issues:
  - Mismatch between homepage and dashboard metrics
  - Inconsistent analytics data
- Required actions:
  - Replace mock data with real database-driven values
  - Ensure consistency across:
    - Homepage
    - Dashboards
    - Analytics views

---

### Analytics Integration (High Priority)
- Each dashboard widget requires a dedicated API.
- Data Engineering team to:
  - Build APIs for all analytics components
  - Support dynamic filters (e.g., 30 days, 1 year)
- Frontend to render charts using API responses.

---

### Authentication & Social Login
- Social login integration (Google, LinkedIn, etc.) is critical.
- Impacts:
  - User authentication flow
  - Database structure
  - Identity mapping
- Current status:
  - Partial/local implementation exists
- Action:
  - Complete integration with Cognito/User Pool replacement.

---

### Create Request Flow (Critical Blocker)
- Most critical pending feature.
- Issues:
  - Additional fields not fully integrated
  - Currency handling issues
  - Submission flow incomplete
- Requirements:
  - Persist all request data (including dynamic fields & attachments)
  - Validate across all categories and subcategories
- Target: Completion within next few days.

---

### UI/UX Feedback & Improvements
- Issues identified:
  - Inconsistent labels and formatting (uppercase/lowercase issues)
  - Incorrect color usage:
    - Cancelled requests shown in green
    - Low priority shown with red alert icon
  - Underscore-based labels exposed in UI (should be user-friendly)
- Actions:
  - Standardize UI components
  - Improve readability and consistency
  - Replace system labels with user-friendly text via i18n

---

### Privacy & Access Control
- Sensitive data (e.g., phone numbers) should not be exposed to unauthorized users.
- Role-based access control required:
  - Volunteer data visible only to relevant roles (e.g., Lead Volunteer)
- Ensure privacy compliance across dashboards.

---

### Language & Internationalization (i18n)
- Multi-language support implemented but needs refinement.
- Issues:
  - Grammar and translation inaccuracies
- Actions:
  - Validate resource files with native speakers
  - QA team to test all supported languages
  - Improve clarity and usability of translated text

---

## Action Items

### Product Managers
- Finalize organization size definitions.
- Validate collaborator onboarding flows.
- Ensure UX consistency across all pages.
- Prioritize MVP 1.2 features.

### Frontend Team
- Fix breadcrumb navigation logic.
- Replace mock data with API-driven data.
- Implement UI/UX improvements (labels, colors, formatting).
- Integrate analytics APIs for dashboards.

### Backend / Data Engineering
- Build APIs for analytics dashboards.
- Support organization recommendation logic (location-based + LLM).
- Ensure request creation flow persists complete data.
- Enable collaborator data ingestion into organization table.

### Security / Auth Team
- Complete social login integration.
- Align authentication flow with database and user roles.

### QA Team
- Validate:
  - Data consistency across dashboards
  - Request creation flow across categories
  - UI/UX fixes
  - Multi-language support accuracy

</details>

<details>
<summary> Scrum Meeting - 03/25/2026 </summary>

# Minutes of Meeting (MoM)

**Date:** March 25, 2026  
**Topic:** Collaborators Data, API Integration, Development Status  

---

## Topics Discussed

### Collaborators Data & Database Integration
Discussion focused on collecting and structuring collaborator data.

**Key points:**
- Existing Google Form for collaborators is **inconsistent and incomplete**
- A **new form is being created** to standardize data collection
- Form fields must **align with Organization table schema** in the database
- This will ensure **seamless data integration and merging**

**Dependencies:**
- Waiting for database support to:
  - Finalize schema alignment
  - Assist with data integration

**Challenges:**
- Delay due to limited availability of database team resources
- Need for a **dedicated representative from DB team**

---

### API Integration (Analytics Dashboard)
Transition from mock data to real APIs.

**Current Status:**
- Analytics dashboard built using mock data
- Moving towards **actual API integration**

**Requirements:**
- Need support from:
  - Database team
  - Backend team
- Request for **one representative from each team** to collaborate

---

### Development Status (Sprint Progress)
General update on development progress.

**Highlights:**
- Work ongoing on:
  - Collaborators module
  - Translations
  - Operations-related tasks
- Some contributors recently onboarded and ramping up

**Concerns:**
- Lack of clarity on overall sprint (MVP) progress
- Need better visibility into blockers and task completion

---

### Frontend & Backend Dependencies
Several frontend features are blocked due to backend dependencies.

**Key blockers:**
- Approval flows cannot be tested due to missing backend APIs
- Integration work pending for multiple features

**Example:**
- Volunteer-related flows completed on frontend but waiting for backend APIs

---

### Invitation / Request Flow (Additional Fields)
Discussion on handling additional fields in request flow.

**Current Implementation:**
- User ID and Request ID integrated
- Additional fields logic unclear

**Challenges:**
- Confusion around:
  - Concatenated category ID structure (e.g., 3.1.8.1.2…)
  - Parsing and applying logic

**Dependencies:**
- Requires clarification from:
  - Frontend team (request structure)
  - Product/Tech lead (logic definition)

---

### AI / GenAI Endpoint Work
Work ongoing on GenAI-related endpoints.

**Status:**
- Development in progress
- Team has a dedicated sync meeting planned

**Challenges:**
- Pending clarifications due to absence of key stakeholder
- Some decisions blocked until alignment

---

## Action Items

### Database Team
- Provide representative for collaboration
- Support schema alignment for collaborators data
- Assist in API integration

---

### Frontend Team
- Share request structure for additional fields
- Coordinate with backend for integration
- Continue collaborators UI implementation

---

### Backend Team
- Provide APIs required for:
  - Approval flows
  - Dashboard integration
- Support API integration with frontend

---

### Product / Leadership
- Clarify logic for additional fields (category ID structure)
- Provide guidance on request flow implementation
- Ensure team alignment despite availability gaps

</details>

<details>

<summary> Scrum Meeting - 03/18/2026 </summary>

<details>

**Date & Time:** 03/18/2026 | 01:00 PM EST 
## Topics Discussed

### Search Functionality
A global search feature will be implemented across the application.

**Search should:**
- Accept free-text input
- Work across:
  - Users (First Name, Last Name)
  - Request ID
  - User ID
  - Subject / Description
  - Category
  - Volunteers
- Return 10–15 ranked, clickable results

**Approach:**
- Use **fuzzy search** (preferred over text-based)
- Rank results using match scores
- Exact matches = highest confidence

**Considerations:**
- Apply role-based access control
- Interpret user intent (ID vs name vs text)
- Start simple → iterate based on feedback

---

### Search Scope & Behavior
- Search must be **application-wide**
- Not limited to a single page/table
- Display results in popup or results page
- Support partial matches (wildcards/fuzzy logic)

---

### Collaborators & Organization Data
- Use **Organization table** (no separate table)

**Requirements:**
- Marketing team to provide:
  - Organization details
  - Category mapping
  - Profit/Non-profit type

**Notes:**
- Duplicate entries allowed for different locations
- All collaborators treated as organizations

---

### Location-Based Recommendations
**Future enhancement:**
- Enable **“near me” search**

**Requirements:**
- Show results within a radius (e.g., 10 miles)
- Improve relevance using user location

---

### AI & Database Integration
- Combine:
  - LLM-generated data
  - Internal database data

**Responsibilities:**
- Data Engineering to merge results
- Remove duplicates before frontend response

---

### Help Request Creation (Critical Blocker)
**Status:** Blocked (High Priority)

**Expected Flow:**
1. Create request (store main data)
2. Generate Request ID
3. Store additional fields
4. Upload attachments (S3)
5. Return success + Request ID

---

### Dashboard & Data Handling
- Replace mock data with real APIs

**Role-based data:**
- Beneficiary → own requests
- Volunteer → assigned requests
- Admin → all requests

**Pagination:**
- Mandatory
- Fetch only required records
- Avoid large payloads

---

### UI / UX Improvements

#### Navigation & Breadcrumbs
- Must reflect actual navigation path  
- Current issue: Hardcoded breadcrumbs  

---

#### Collaborator Ticker
- Scrolling ticker for logos + names

**Enhancements:**
- Make clickable
- Redirect to collaborators page
- Scroll to selected organization

**Goal:**
- Improve engagement

---

### AI Chat & Context Handling
**Current:**
- Pass conversation history in API

**Future:**
- Move to vector DB / RAG

**Considerations:**
- Handle multiple users
- Maintain context consistency

---

### Workflow Automation (Step Functions)
- Automate request lifecycle

**Requirements:**
- Use Lambda functions
- Ensure output-input mapping across steps

**Next Steps:**
- Assign ownership per team
- Convert workflow into state machine

---

### Volunteer Assignment Enhancement
**New Feature:**
- Search and manually assign volunteers

**Functionality:**
- Search by name
- Select and assign

---

### File Upload Handling
- Reuse existing S3 upload logic

**Applies to:**
- Volunteer identity uploads
- Help request attachments

---

## Action Items

### Product / PM Team
- Define search scope and behavior
- Validate access control rules
- Review UI improvements

---

### Development Team
- Implement fuzzy search
- Integrate search with DB
- Complete Help Request API (High Priority)
- Implement role-based dashboard APIs
- Add pagination
- Fix breadcrumbs
- Enable clickable ticker

---

### Data Engineering
- Merge AI + DB results
- Remove duplicates
- Support location-based queries (future)

---

### AI / GenAI Team
- Improve prompt quality
- Support search interpretation
- Maintain context handling

</details>



<summary> Scrum Meeting - 01/20/2026 </summary>

**Date & Time:** 19/11/2025 | 01:00 PM EST 
## Topics Discussed

### Sign-Up Page & Login Flow

* The login page provides a single option for new users: **Sign Up**.
* Sign-up flow requires users to:

  * Enter personal details
  * Agree to Terms and Conditions
  * Submit the form
* Required fields:

  * First Name
  * Last Name
  * Email
  * Phone Number
  * Country
* Privacy and security concerns were highlighted, especially among younger users who are reluctant to manage multiple passwords.
* Social login options were strongly recommended to improve adoption and security:

  * Google
  * LinkedIn
  * Amazon
  * Facebook
* Robust error handling is mandatory:

  * Every error, warning, or success message must have a **unique Saayam code**

    * Example:

      * “First Name is required” → Saayam 2001
      * “First Name must contain only alphabets and spaces” → Saayam 2002
  * Saayam codes remain constant across all language translations.
* Product Managers must define **input examples** for each field to guide users on expected formats.


### Analytics & Dashboard Pages

* Dashboards should avoid long, scroll-heavy layouts.
* Content should be split into **sub-tabs** for readability.
* Graph placement and layout guidelines:

  * Key graphs (e.g., Request Volume Trend, Request by Category) should be left-aligned.
  * Font size, spacing, and labels must be consistent.
  * Two graphs per row are acceptable to improve density without clutter.
* AWS CloudWatch integration:

  * Clicking analytics metrics should open the correct CloudWatch view.
  * One-click workflows are required for faster investigation.
* Product Managers are responsible for reviewing and approving final UX/UI layouts.


### Request Tables & Filters

* Standardized column order for request tables:

  1. Request ID (leftmost, most actionable)
  2. Subject
  3. Category
  4. Updated Date (default sort, descending)
  5. Creation Date
* All columns should be sortable.
* Filtering requirements:

  * Filters must correctly reflect displayed rows vs total entries.
  * Filters should update accurately when applied or removed.
  * Height, spacing, and alignment must be consistent.
* A known issue was highlighted where removing a filter reduced visible rows incorrectly.
* Product Managers must ensure **consistent table behavior across all dashboards**.


### Volunteer Promotion & Volunteer Dashboard

* Admins and Stewards require a new tab listing users applying to become volunteers.
* Admin functionality:

  * Review volunteer applications
  * Promote users via a single action
* Volunteers may assist multiple beneficiaries.
* Volunteer dashboard must include a **Beneficiary ID** column.
* Standard column order:

  * Request ID
  * Beneficiary ID
  * Subject
  * Category
  * Updated Date
  * Creation Date
* Clicking a Beneficiary ID navigates to the user profile for direct communication.

### Time Handling & Display

* Backend timestamps are stored in **GMT**.
* Front-end converts time automatically to the user’s local time.
* Correct local time display is critical for accurate sorting when users submit multiple requests per day.
* Time zones (PST, EST, etc.) do not need to be explicitly displayed.



### UX/UI Improvements

#### Page Layout & Length

* Long pages should be broken into 2–4 sub-tabs.
* Shorter pages reduce scrolling and improve usability, especially for younger users.

#### Graphs & Analytics

* Graph labels should be left-aligned.
* Consistent font size and spacing across all graphs.
* Related graphs can be grouped in the same row to save space.

#### Tables & Columns

* Important columns (e.g., Request ID) must remain leftmost.
* Default sorting should always show the most recent updates first.
* Filters and sorting must be thoroughly tested.

#### Spacing & Consistency

* Fix inconsistencies in:

  * Column heights
  * Tab spacing
  * Label sizes
* UI should appear visually cohesive across all pages.

#### User-Friendly Design Principles

* Less clutter
* Clear visual hierarchy
* Fast comprehension of key information



### Error Handling & Saayam Codes

* Every message (error, warning, success) must include:

  * **Saayam Code**
  * **User-facing message**
  * **Remedy / corrective action**
* Benefits:

  * Easier debugging
  * Platform-wide consistency (web, mobile)
  * Searchable documentation
* Code ranges:

  * Frontend: 0–3000
  * Mobile: 3000–6000
* Codes must be sequential and never reset.
* Saayam codes are mandatory across **all application flows**, not just sign-up.


## Action Items

### Product Managers

* Define examples for all sign-up and login fields.
* Review and approve dashboard layouts, graphs, tables, and filters.
* Ensure volunteer dashboards include Beneficiary ID routing.
* Validate UX/UI consistency across the platform.

### Development Team

* Implement sign-up and login flows with social login options.
* Implement Saayam codes across all messages.
* Ensure tables, filters, and sorting function correctly.
* Convert all timestamps to local user time.
* Replace placeholder data with real database records.

### QA / Testing

* Test dashboards, volunteer flows, and time conversions.
* Verify sorting, filtering, and column consistency across all dashboards.






<summary> Scrum Meeting - 11/19/2025 </summary>

**Date & Time:** 19/11/2025 | 01:00 PM EST 

## Topics Discussed:

## Create Help Request Page

- Add a Mic Icon  
- Add a Language Icon  
- When attached file button is clicked, the file needs to be downloaded  
- The first tab to show on the page is titled as “Description” and it should contain:  
  - Subject  
  - Description  
  - Request Category  
- The rest comes under a second tab that’s named “Attributes” (a different appropriate name can be suggested)  
- The “Request Category” has to be renamed to just “Category”  


## Dashboards

- There was a confusion between the Delete and Cancelled statuses  
- It was suggested that:  
  - Delete can be used when the end user deletes a request  
  - Cancelled Status can be used by the Admin  

</details>

<details>

<summary> Scrum Meeting - 11/18/2025 </summary>

**Date & Time:** 18/11/2025 | 01:00 PM EST 

**Attendees: Rao Bhethanabotla, Priyanka Tiwari, Sudhisha Palle, Achyuth Kumar Miryala, Anuhya Mandava, Arjun Rai, Astha Sharma, Bhargav Mylavarapu, Divyaraj Singh Nirwan, Jemin Miyani, Kaki Bhavana Shree, Likhith Kumar Vuchooru, Pradumna Patki, Priyanka M, Rithika Mary, Shambhavi Satish Patil, Sriya Avirneni, Teja Vadapalli, Ushasree Perakalapudi, Vedant Brahmbhatt, Saket Thorat

**Topics Discussed:** 

**System Architecture & User Roles**

* The platform connects four main actors: beneficiaries (people who need help), volunteers (who provide help), organizations (for-profit/non-profit that can assist with larger tasks), and donors (who provide funding).
* The system has five different dashboards corresponding to different user roles within the application.
* The platform currently supports six help categories including education support, food and essentials, with plans to expand in future releases.

**Application Features & Workflow**

* Beneficiaries can create help requests in specific categories through the beneficiary dashboard.
* When a help request is submitted, the system tries to find matching volunteers.
* If volunteers determine they can't handle a request, they can connect beneficiaries with appropriate organizations.
* Emergency contact information is provided for urgent situations where beneficiaries can't wait for volunteer matching.
* The platform includes LLM-based support (generative AI) to provide automated assistance.

**Technical Architecture**

* The system uses a cloud-native architecture with microservices.
* Data engineering teams crawl the web to collect organization information and categorize it to match help categories.
* Python-based APIs return organization information to the frontend when requested.
* The platform has separate development and production sites, with internal team members using the development site.
* Authentication is handled through signup, OTP verification, and login processes.
* A mobile application is planned for the next release after the current web application.

**Dashboard Development**

* Admin and Super Admin dashboards provide analytics capabilities to monitor:
    - Organization performance
    - Infrastructure issues in AWS cloud
    - Google Analytics data
* The analytics tab should be prioritized to immediately highlight critical issues (like database failures) that need urgent attention.
* Super Admin dashboard and Admin dashboard currently have similar content but may be differentiated.

**Project Management Process**

* Business Analysts are responsible for getting features implemented end-to-end, coordinating with frontend, backend, database, and QA teams.
* Product Managers represent end users and provide feedback on features and functionality.
* Teams use GitHub for task management with Kanban boards to track progress.
* New team members can either pick up tasks from the "To Do" column or join existing team members to learn.
* Documentation is maintained in wiki pages, though team member information is sometimes outdated due to turnover.

**Follow-Up Actions:** 

* Virat to work on the next set of help categories for future releases.
* Product managers to fix filters on the analytics tab (should only appear under "all requests").
* Bhavna to create a GitHub task for the super admin dashboard work, identify all team members involved, and establish ETAs.
* Team to complete analytics tabs for admin dashboards with infrastructure metrics as the first priority.
* Business analyst team to provide final ETA for release (potentially mid-January instead of December 19th).

</details>

<details>
<summary> Scrum Meeting - 10/28/2025 </summary>

**Date & Time:** 10/28/2025 | 01:00 PM EST  

**Attendees:** Rao Bhethanabotla, Priyanka Tiwari, Sudhisha Palle, Achyuth Kumar Miryala, Anuhya Mandava, Arjun Rai, Astha Sharma, Bhargav Mylavarapu, Divyaraj Singh Nirwan, Jemin Miyani, Kaki Bhavana Shree, Likhith Kumar Vuchooru, Pradumna Patki, Priyanka M, Rithika Mary, Shambhavi Satish Patil, Sriya Avirneni, Teja Vadapalli, Ushasree Perakalapudi, Vedant Brahmbhatt, Saket Thorat  

**Topics Discussed:**  
* **Marketing Collaboration:**  
  * Need to identify top 5–6 collaborator organizations per help category and assign volunteers accordingly.  
  * Marketing efforts to follow a structured CRM approach — tracking contact attempts, responses, and follow-ups in GitHub issues or internal trackers.  
  * Example organizations shared: *Calm, Healthy, Happy Org* and *Shankara Eye Foundation (Gift of Vision)* to be added as collaborators.  
  * Marketing volunteers to work jointly with product managers when reaching out externally.  

* **Official Email Access:**  
  * Team reminded to use `@saayamforall.org` emails for outreach.  
  * Rao to share Nettigritty webmail access details with the exec team.  
  * Volunteers can request official IDs through the executive group for verified communication.  

* **Finance & Cross-Team Collaboration:**  
  * Finance members to be invited to PM/BA meetings since every use case involves cost implications.  
  * Non-technical volunteers (e.g., from finance, robotics) encouraged to create new help categories or extend existing ones aligned with their expertise.  

* **Product Documentation:**  
  * Healthcare and well-being use case reviewed as a model example; other categories to follow similar structure.  
  * Product managers must ensure numbering consistency (main category → subcategory → additional fields).  
  * Labels in UI and wiki to match exactly (e.g., “Medical Consultation” = 5.1).  
  * English labels finalized first; front-end will translate dynamically per locale.  
  * Drop-down options must follow uniform grammar — all nouns or all verbs.  

* **Architecture Clarification:**  
  * System relies on numeric constants (e.g., 5.1, 5.1A) for backend mapping; labels vary by language.  
  * Additional fields (A, B, C) denote dynamic UI prompts triggered during form completion.  
  * Changes to numbering must stop once values are committed to the database (“frozen” constants).  

* **Follow-Up Actions:**  
  * Product Management & BA Teams:  
    * Review all six use cases for numbering and field consistency.  
    * Remove unused “Step” columns and finalize additional fields (A, B, C format).  
  * Priyanka & Likhith: Host follow-up meeting at **3:00 PM EST** for cross-team correction session.  
  * Marketing: Begin collaborator outreach with confirmed organizations; use official emails.  
  * Rao: Provide webmail access link to executive group.  

</details>

<details>
<summary> Scrum Meeting - 10/22/2025 </summary>

**Date & Time:** 10/22/2025 | 01:00 PM EST  

**Attendees:** Rao Bhethanabotla, Aaryan Wagh, Vidhi Upadhyay, Harsh, Pallavi Chitrada, Anmol Bhatta, Mary Ritika, Sharanya Gowda, Priyanka Tiwari, Prathamesh  , LikithKumar, Bhargav Mylavarapu

**Topics Discussed:**  
* **Business model & actors:** Monetization via ads and commissions; Defined actors: Beneficiaries (requesters), Organizations (explicitly includes for-profit and non-profit — replace “voluntary organization” everywhere), Volunteers, Donors.
* **Razorpay / Payments UI:** Razorpay demo was simulated. Logo missing; alignment problems vs PayPal/Stripe; Recommendation: center-align single-row payment options and ensure consistent logos and text casing (e.g., “Make a Donation”).
* **Error message / code framework:** Standardize information/warning/error codes (goal: globally recognizable codes like “SAAYAM-200”); Codes must be constant across 12 supported languages; messages localized; Maintain a wiki table of codes so search engines and users can find them.
* **Localization / Translators:** Need native speakers to produce colloquial, user-friendly translations rather than literal Google Translate results; Create and surface a translators group (Saayam Translators) in product pages and resource bundles.
* **Authentication & Security:** Cognito used for auth; educate users about weak passwords and dark web risks; Emphasize security hygiene and monitoring.
* **Architecture & Performance:** Dashboard data rendered from API Gateway → microservices (request, volunteer, etc.); Use ElastiCache for enumerations/caching to avoid hitting DB for reads; Microservices must have separate DB credentials to monitor read/write capacity per service.
* **Delegation & Task Management:** Assign leads for categories (Food & Essentials, Clothing Assistance, etc.); Use GitHub for task tracking and assignees; Rao emphasized delegation as a leadership skill.
* **Quality & Reliability:** Maintain high UX standards and disaster-recovery readiness (Amazon outage example).
* **Rao’s LinkedIn/analytics visibility:** project will be watched by industry peers — quality matters.  

**Action Items:**  
* Replace the term “voluntary organization” with “organization” everywhere in the UI, documentation, and presentations.
* Rename AWS AppConfig to a more suitable name such as parameters form or equivalent configuration method.
* Create a central error code table in the web app wiki, including code, message type, English message, and example usage.
* Display error numbers/codes in the UI for all information, warning, and error messages.
* Maintain consistent sign-in/login terminology across all navigation links and page headers.
* Add Razorpay logo and ensure it is properly aligned and visually consistent with PayPal and Stripe options.
* Center-align the Razorpay button when it’s the only payment option on the page.
* Correct text casing on payment-related headings (e.g., “Make a Donation”).
* Conduct a UI visual audit to ensure proper alignment, spacing, capitalization, and consistency across all pages.
* Create a translators group and list translator names on product pages and resource bundles for all supported languages.
* Recruit native speakers for translations to ensure colloquial, user-friendly language.
* Add translator ownership and supported languages to the product wiki.
* Use ElastiCache for caching enumerations to reduce database read load.
* Ensure each microservice uses separate database credentials to monitor read/write capacity.
* Implement monitoring for database read and write usage across microservices.
* Ensure enumerations and status values are exposed correctly via the API Gateway and mapped to localized UI text.
* Standardize six request statuses (Created, Matching Volunteer, Managed, Resolved, Cancelled, Deleted) and localize them.
* Assign category leads (e.g., Food & Essentials, Clothing Assistance, etc.) and document ownership.
* Track all project tasks and deliverables through GitHub issues with assigned owners and due dates.
* Include translator details, error code reference, and supported language list in the project wiki.
* Document naming conventions for all code identifiers (e.g., SAAYAM-200 format).
* Add a note in the wiki clarifying that organizations can be both for-profit and non-profit.
* Ensure UX consistency for icons and message display (info, warning, error).
* Conduct a full product demo walkthrough before next review session.
* Maintain high-quality standards for UI and resilience, emphasizing production-readiness and recovery planning.
* Ensure analytics and external visibility are properly tracked (LinkedIn, corporate observers).

</details>

<details>
<summary> Scrum Meeting - 10/21/2025 </summary>

**Date & Time:** 10/21/2025 | 01:00 PM EST  

**Attendees:** Rao Bhethanabotla, Saket Thorat, Bhargav Mylavarapu, Poulomi Dey, Mary Rithika Reddy Gade, Parth Deshmukh, Nikhil Rajavarthanan, Divyaraj Singh Nirwan, Akash Chatla, Vaishnavi Mallagundla, Ameena Khan, Astha Sharma, Priyanka Tiwari, Shubham Gajendra Raut, Harsh (Web Dev), Pranai, Patiolla Akhila, and Charles Revanth 

**Topics Discussed:**  
* Importance of maintaining weekly timesheets for documenting active work and compliance purposes.  
* Razorpay integration update — progress on backend setup; API key access requires verified business account. Rashmi and Srija identified as prior contributors for reference.  
* Volunteers advised to complete one task at a time before switching between projects or teams.  
* Rao explained DevSecOps setup — AWS services (Parameter Store, Elastic Cache) and use of Pulumi for infrastructure automation.  
* Discussion on GitHub Actions for CI/CD in place of Jenkins for open-source pipelines.  
* Overview of Generative AI usage — system currently consumes LLM responses (e.g., Grok) for “More Info” requests; no in-house model hosting.  

**Action Items:**  
* Volunteers: Update and submit weekly timesheets.  
* Bhargav: Continue Razorpay integration; coordinate with Rashmi for API setup.  
* DevSecOps Team: Maintain CI/CD via GitHub Actions and Pulumi setup.  
* Interested volunteers (Poulomi, Rithika): Align with Gen-AI or DevSecOps teams as per assigned tasks.  

</details>

<details>
<summary> Scrum Meeting - 10/14/2025 </summary>

**Date & Time:** 10/14/2025 | 01:00 PM EST  

**Attendees:** Rao Bhethanabotla, Aakash Bhanushali, Abhay Patil, Abhiroop Somisetty, Akshay Bhagwat, Bharghav Mylavarapu, Divyaraj Singh Nirwan, Foram Raiyani, Hari Bolla, Kulnal Gulati, Lalith Kumar Dabilpuram, Monika Dhukia, Nikhil Rajavarthanan, Priyanka Tiwari, Parth Deshmukh, Pavani, Pranai,  Rithvik Mysore Narasimhamurthy, Shyami Govind, Snidhi Reddy Gudoor, Veda Sahaja Bandi, Virat Sharma, and Saket Thorat  

**Topics Discussed:**  
* **Volunteer Introductions:** New volunteers from data analytics, HR, and marketing shared brief intros; orientation on GitHub wiki structure and project expectations.  
* **Naming & Professional Identity:** Discussion on owning full legal names professionally; Rao advised keeping proper Zoom/LinkedIn display names and avoiding abbreviations.  
* **Resume & ATS Awareness:** Explained how Applicant Tracking Systems (ATS) scan resumes using conditional logic; importance of clear formatting, keyword optimization, and truthful visa information.  
* **Open Source Orientation:** Walkthrough of GitHub repositories (`docs`, `architecture`, `webapp`, `volunteer-service`); all contributors must understand wiki navigation and documentation editing.  
* **Programmatic Roles:**  
  * Frontend – React & React Native.  
  * Backend – Java (requests/volunteer) and Python (communications, data, ML).  
  * Database – Aurora PostgreSQL.  
  * Cloud Services – AWS Cognito, API Gateway, S3, and DevSecOps setup.  
  * Goal: MVP 1.0 release by **Dec 31, 2025**.  
* **Non-Programmatic Roles:** Overview of Product Managers, Business Analysts, Project Managers, and Marketing/Finance teams. Each BA/PM acts as an end-user representative responsible for usability and requirement clarity.  
* **UI/UX Alignment:** Example shared on *Sign In → Login* mismatch; PMs/BAs to verify page headers and link names for user consistency.  
* **Language & Accessibility:** Application now supports **12 languages**, including Arabic and Urdu. Introduced accessibility standards — **Material Design**, **WCAG compliance**, and acronyms **I18N**, **L10N**, **A11Y**.  
* **Agile Frameworks:** Explained Agile as *“iterative development”*; difference between Scrum (sprint-based) and Kanban (continuous flow). Saayam currently follows the **Kanban approach**.  
* **Marketing & Outreach:** Volunteers encouraged to join marketing team for social media presence, donor outreach, and fundraising efforts.  
* **Career Advice:** Rao emphasized practical learning, certifications (AWS/Azure/GCP), and resume improvements for employability.  

**Action Items:**  
* Product Managers/BAs: Verify UI labels, create/update page ownership table, and maintain consistency in link-to-page mapping.  
* Dev/Backend: Finalize volunteer and request microservices; maintain AWS configurations.  
* QA/UX: Ensure accessibility compliance (color contrast, ARIA labels, mandatory fields).  
* Localization Leads: Add Arabic and Urdu entries, assign native language reviewers.  
* All Volunteers: Register on the dev app, test features, and update respective wiki pages.  

</details>

<details>
<summary> Scrum Meeting - 09/30/2025 </summary>

**Date & Time:** 09/30/2025 | 01:00 PM EST  

**Attendees:** Rao Bhethanabotla, Pradumna Patki, Abhay Suresh Patil, Allen Mathews, Ashirwad Srivastava, Divyaraj Singh Nirwan, Gopal Raj Suresh Dummugudupu, Nikhil Rajavarthanan, Panth Patel, Prashanna Prasai, Pruthvish Reddy, Rishab Muzhangathu, Rithvik M N, Sparsha, Subhash, Sylvester Rodrigues, Saket Thorat  

**Topics Discussed:**  
* **MVP Planning:** PMs to document key pages and responsible owners for 1.0 and 1.2 releases.  
* **Page Ownership Table:** Each page must list PM, BA, QA, UX, and Dev contacts; reference layout from DevSecOps Dashboard.  
* **UI/UX Consistency:** Uniform error, warning, and info message formats required; add “All fields mandatory” note on signup.  
* **Mobile & QA:** Majority of users on mobile; QA to test Android/iOS across major browsers.  
* **Localization:** MVP supports 10 languages; identify native speakers per language for UI validation. Explore adding Arabic and Urdu later.  
* **GDPR Compliance:** Ensure PII handling meets EU standards; data hosted in AWS Ireland (EU) and Virginia (US).  
* **AI Tools:** Encouraged use of Gemini and Meta AI for drafting, communication, and documentation.  

**Action Items:**  
* PMs/BAs: Build MVP Page Ownership Table; finalize message formats per page.  
* QA: Create mobile test matrix and multilingual checks.  
* UX: Add mandatory field note and align message display.  
* Localization Leads: Assign native speakers for each supported language.  
* DevSecOps: Align wiki dashboard visuals with DevSecOps template.  

</details>

<details>
<summary> Scrum Meeting - 09/23/2025 </summary>

**Date & Time:** 09/23/2025 | 01:00 PM EST  

**Attendees:** Rao Bhethanabotla, Akshay Bhagwat, Divyaraj Singh Nirwan, Likhith Kumar Vuchooru, Nikhil Rajavarthanan, Raj (iPhone), S Nikita, Subhash, Sudhisha Palle, Saket Thorat  

**Topics Discussed:**  
* **Social Media & Credentials:** Need to maintain official account URLs in the wiki; credentials to be managed securely by designated leads. Usernames/passwords must not be posted in shared docs.  
* **Digital ID Cards:** Reviewed Pranitha’s draft. Suggestions: include organization mottos, ensure company name is visible, and keep design one-sided for digital use. Cards to be distributed in PDF format, with future option to explore QR/NFC sharing at conferences. Meghana may need one for IIT conference.  
* **Volunteer Promotion Flow:** Four-step wizard (terms acceptance, ID upload, skills, availability). Need for a volunteer table to track step-by-step progress and allow users to resume. Verification required before final promotion; HR team or third-party service to validate IDs.  
* **Database Design:** Separate volunteer table preferred for efficiency. Option to use triggers for location updates and to track journey status. Volunteers promoted only after HR verification.  
* **Location Tracking:** Volunteers’ locations to be updated every 5 minutes to match with in-person requests. User login locations may also be tracked for fraud detection (e.g., multiple logins from different countries/devices).  
* **Generative AI:** Team applying LLMs to classify help requests and enrich dashboards. Example: predicting “food assistance” when user writes “vegetarian food.” Also integrating with Grok for request detail enrichment.  
* **UI/UX Consistency:** Inconsistencies identified (e.g., signup collects phone + email, but login allows email only). Need consistent error/warning/information formats and icons across all pages.  

**Action Items:**  
* Marketing/Design: Finalize digital ID card template with mottos, company name, and QR option.  
* Product Managers/BAs:  
  * Review and document volunteer wizard requirements clearly.  
  * Standardize field usage and error/warning message formats across pages.  
* Dev/DB Team:  
  * Implement volunteer table to track promotion journey.  
  * Configure location tracking for volunteers (5-minute frequency).  
* HR Team: Verify uploaded IDs before promoting volunteers.  
* Generative AI Team: Refine categorization model and integrate external data enrichment.  

</details>

<details>

<summary> Scrum Meeting - 09/16/2025 </summary>

**Date & Time:** 09/16/2025 | 1:30 PM PST  

**Attendees:** Rao Bhethanabotla, Akshay Bhagwat, Niharthi Muddada, Likhith Kumar Vuchooru, Nikhil Rajavarthanan, Saket Thorat, Shreya (Business Analyst).

**Topics Discussed:**  
* Importance of documenting in GitHub wiki pages over Google Docs for accessibility and security.  
* Roles clarified between Product Managers and Business Analysts; product managers represent end-users, while BAs ensure feature completion internally.  
* Detailed walkthrough of login page requirements: Product Managers to define requirements, UX team to design mockups, frontend to implement, backend with AWS Cognito for authentication.  
* Identified missing features (cancel button, consistency in UI across pages, breadcrumb navigation, submit/cancel order uniformity).  
* Discussion on user experience consistency: importance of uniform UI elements across the app.  
* Review of *Food & Essentials* use case: hierarchical categories, need for clear subcategories (up to 5–6 levels).  
* Emphasis on clear, unambiguous requirement writing to avoid confusion (example: food assistance should specify cooked/uncooked, in-person/remote).  
* Importance of product managers stepping into the end-user’s shoes, ensuring clarity and usability in requirements.  
* Collaboration strategy: Marketing and Data Engineering to jointly work on *Food Assistance* use case.  
* Marketing concern on outreach: difficulty finding direct email contacts vs. phone calls; suggestion to use official Saayam email IDs for credibility.  
* Action to leverage MetaEA tool for quick identification of potential collaborators (e.g., Second Harvest, Martha’s Kitchen).  

**Action Items:**  
* Akshay & Niharthi to update and align use case documentation format and template by Thursday’s Product Managers meeting.  
* Product Managers to define additional fields (e.g., dietary restrictions) using lists/dropdowns in wiki pages.  
* Marketing to continue outreach to collaborators using lists (received from Aryan & Manoj) and document in tracker.  
* DevSecOps team to provide Saayam official email IDs for outreach.  
* Marketing & Data Engineering teams to coordinate on *Food Assistance* collaborator outreach.  
* Product Managers and Business Analysts to review and standardize requirement formats across all categories.  

</details>

<details>

<summary> Scrum Meeting - 09/03/2025</summary>

**Date & Time:** 09/03/2025 | 10:00 AM EST  

**Action Items**


**Discussion Points & Action Items**

## 1. Frontend / Volunteer Microservice – Notifications

- When a user logs in, the system should highlight pending notifications that the user has not read yet.

## 2. Frontend / Volunteer Microservice – Profile Picture

- Implement end-to-end integration for profile picture handling including path check and storage.

## 3. Volunteer Microservice & Frontend – Address Validation before Help Request

- Before creating a help request, the system should validate if the user’s profile contains a complete address (Street, State, ZIP, etc.).

- If the address is missing/invalid, redirect the user to the Personal Information (Edit Mode) page with an indication that the address needs to be updated.

</details>

<details>

<summary> Scrum Meeting - 08/27/2025</summary>

**Date & Time:** 08/27/2025 | 10:00 AM EST  

**Action Items**

## 1. Mobile Application – Advertisements
- Owner: Rashmi & Mobile App Team
- Action: Add AdMap on all pages of the mobile app. Include one ad at the bottom and one as a screen blocker, similar to the website.
- Next Step: Check with Google for the required process related to advertisements before the release of the smartphone application (AdMob integration).

## 2. Website – About the Team Page
- Owner: Rashmi
- Action: Update the About the Team page. Add new executives and clean up existing pictures for 1.0 MVP.

## 3. Error Codes & Messages
- Owner: Rashmi
- Action: Change the error code range to reassign more codes for both Mobile App and Web App. Ensure every message has a unique error code.

## 4. Resource Bundle – Language Support
- Owner: Rashmi
- Action: Implement a resource bundle to show translated error messages to end users.

## 5. Repeatable Scripts
- Owner: Anmol & Rashmi
- Action: Pull scripts for repeatable tasks to ensure consistency across environments.

## 6. Security for Sign-In/Sign-Up
- Owner: Anmol & Rashmi
- Action: Research and validate security aspects during sign-in/sign-up, including checking location and timing correlations.

## 7. Login Flow Improvement
- Owner: Rashmi
- Action: Fix login delay issue. Remove the 3-second wait and immediately show the spinning wheel during login.

## 8. Requests Page – Table Format
- Owner: Koushi (with UX Engineers)
- Action: Tweak columns in the requests page (post-login). Finalize look and feel with UX team before implementation by the Web App team.

## 9. Requests/Dashboard Enhancements
- Owner: Rashmi
- Action 1: Add a distinct box when user selects “No” in For Self field.
Action 2: Define what fields/data from Create Request should display on dashboard.
Action 3: Finalize notification look and feel, with Volunteer Micro Services team.

## 10. Create Help Request – Address Flow
- Owner: Rashmi
- Action:
	• Ensure user’s address is saved in profile before creating new request.
	• If address missing, navigate user to personal information page.
	• Read-only page → no asterisk. Editable page → asterisk shown.
	• Users can only move forward if required fields are completed; otherwise, remain on page with warning.
	• Remove asterisk from disabled Country field in profile page.

## 11. Profile Page – Image Upload
- Owner: Koushi
- Action: Enable new users to upload profile image. Store image in S3 and display it on login/usage of website.

## 12. Logging & Debugging Guidelines
- Owner: Dev Team, QA Team & Rashmi
- Action:
	• Do not log sensitive information (visible in browser inspect).
	• QA to confirm via logging levels.
	• Research dynamic debugging and debugger tools.
	• Follow OWASP Top 10 guidelines. - https://owasp.org/www-project-top-ten/

</details>

<details>

<summary> Scrum Meeting - 08/26/2025</summary>

**Date & Time:** 08/26/2025 | 10:00 AM EST  

**Attendees:** Rao Bhethanabotla, Niharthi Muddada, Akshay Bhagwat, Prachi Rajesh Khopkar, Shreenithi Sivakumar, Pratik Darade, Saket Thorat  

**Topics Discussed:**  
* MVP Progress: 0.5 and 0.8 releases completed (AdSense integration).  
* 1.0 MVP to include help categories: food, clothing, housing, education, elderly support.  
* Product Managers/Business Analysts to finalize use cases and define additional fields (e.g., tutoring subject, dietary needs).  
* Marketing & Outreach: Marketing repo linked to MVP board. Collaborator organizations (nonprofit/for-profit) must be identified; written permission required to display logos. Partner logos to be featured on site, including ticker format.  
* Social Media: Wiki page to track official accounts (YouTube, LinkedIn, TikTok, Instagram, etc.). Credentials to remain with exec members. Official name: **Saayam For All**.  

**Action Items:**  
* Product Managers: Review and finalize help category use cases.  
* Marketing Team:  
  * Set up project board in repo.  
  * Coordinate outreach to organizations and obtain logo permissions.  
  * Update wiki with social media accounts.  
* All Volunteers: Test development site features and provide feedback.  

</details>

<details>

<summary> Scrum Meeting - 08/15/2025</summary>

**Date & Time:** 08/15/2025 | 10:00 AM PST

**Attendees:** Rao Bhethanabotla, Madhuri Katta, Manojna Angara, Saket Thorat, Anmol Bhatta, Likith Kumar Vuchooru, Sathya Gundla, Maharshi Prajapati.

**Topics Discussed:** 
* AWS services for backend: EventBridge, Parameter Store, ElastiCache.
* Goal: Create a centralized ElastiCache instance (saayam_dev_cache) to be used by both Java and Python-based microservices.
* Initial setup to be done manually in AWS by creating a small, low-cost demo Elastic Cache for testing, then upgrading to a larger instance for production once validated.
* Need to recruit additional Java and Python contributors for this work.
* Requirement to create a wiki page documenting ElastiCache setup and usage.
* Demo to be presented in a future scrum call once Java and Python integrations are ready.

**Action Items:**  
* Madhuri & Manojna: Set up initial ElastiCache instance in AWS.
* Recruit more Java & Python engineers to join the project.
* Draft a wiki page with setup instructions and use cases for ElastiCache.

</details>

<details>

<summary> Scrum Meeting - 8/13/2025</summary>

## 1. Build & Deployment Actions

- Owner: Arjun Pati

- Action: Configure the build action to trigger on any branch push.

- Steps to execute automatically:
-Build
-Test
-Run

## 2. DevSecOps – Repository Access Check

- Owner: DevSecOps Team

- Action: If contributors face issues while making GitHub changes, verify that they have been added to the appropriate Teams. Ensure Teams are linked to the correct repository.

## 3. Static Pages – Browser Language Testing

- Owner: Meghana / UX Engineers
- Action: Test static pages for correct functionality when the browser language is changed.

## 4. Dashboard Mockups

- Owner: UX Team
- Action: Work on all 5 dashboards &Prepare mockups and present them for review.

## 5. Product Roadmap Updates

- Owner: Product Manager / Business Analyst
- Action: Update roadmap slide based on release plans and updates.

## 6. MVP Participation Check

-Action: Confirm with Exes if they wish to be part of 0.8 MVP.

## 7. Unique Error Codes

- Action: Every message in WebApp and Mobile App must have a unique error code. Mandatory for both front-end and back-end teams.

## 8. Rotary Collaboration

- Owner: Samrudh Uchil & Rishitha

- Action 1: Explore opportunities to collaborate with Rotary.

- Action 2: Contact Expansion & Work on acquiring more contacts.

## 9. Static Demo for Conferences

- Owner: UX Team / Rashmi / Sugandha

- Action: Prepare a static demo of the entire Saayam application. Use one category as an example.

- Purpose: Presentation in conferences and upload on YouTube channel.


## 10. Important Links for New Volunteers

- Access Hub – [Service Access Request Guidelines](https://github.com/saayam-for-all/docs/wiki/Service-Access-Request-Guidelines):
Service Access Request Guidelines

- Saayam Groups:
[Saayam Groups Wiki](https://github.com/saayam-for-all/docs/wiki/Saayam-Groups)

- Teams – Team Leads – Contact Info:
[Teams & Contact Info](https://github.com/saayam-for-all/docs/wiki/Teams-%E2%80%90-Team-Leads-%E2%80%90-Contact-Info)

</details>

<details>

<summary>Scrum Meeting - 5/13/2025</summary>

## Attendees:
- Rao Bhethanabotla
- Manoj Mullapudi
- Yugesh Nakkala
- Shehban Patel
- Sair Ram
- Lokesh Vedullapalli
- Irhum Arif
- Juveriya F
- Uzair Pachhapure
- Sparsha
- Lalit Sharma
- Ishita Rastogi
- Keerthi Mandadapu
- Sugandha Agrawal
- Ramya Reddy
- Pranav Sasidharan
- Maharshi
- Advita Ingale
- Sreeja Tudhigeni
- Meghana Karri
- Vishnu Vardhan

## Discussion Points & Action Items:

- Uzair Pachhapure,   Ishita Rastogi, Pranav Sasidharan are the new Product Managers
- Business Analysts & Product Managers   are working on Writing the Use Cases

</details>

<details>

<summary>Scrum Meeting - 4/24/2025</summary>

## Attendees:

- Rao K Bhethanabotla
- Dmitrii
- Manoj Mullapudi
- Sai Srinivasa Murthy   Ammanabrolu
- Praneetha   dr ms
- Vennela
- Deeraj Thakkilapati
- Keerthi
- Shreeda Trivedi
- Ria Shah
- Ramya Reddy
- Swathi Ramesh
- Suprajareddy Anagandula
- Meghana Mendu
- Vighnesh Sridhar
- Suraj Sureshkumar
- Sugandha Agrawal
- Abhinav Nehra
- Uday Sujith
- Aryan Wagh
- Rashmi Bilaskar

## Discussion Points & Action Items:

- It was emphasized that the website needs to be tested on at least three different browsers: Chrome, Firefox, Safari, and Internet Explorer.

- in Executive Team Section Names should be displayed with first and last names, with the middle name as an initial (if available). Each name should be linked to the individual’s LinkedIn profile.

- In the main page the 'Join Us' Section, the current phrase “Looking to Join US?” is to be rephrased with more refined and engaging alternatives.

**Suggested options include:**

1) Join Our Journey to Create Impact
2) Ready to Make a Difference?
3) Become a Part of Our Mission


- In the About Us Section Enhancement, the existing real estate image is too large and should be replaced with a smaller image and can add some informative content in this section to enhance user understanding and engagement.

- The controls for the 5-minute introductory video on the homepage are currently hidden. Unhide the video controls to improve user interaction and usability.

- We can refer the Website of [River Islands Homepage](https://www.riverislands.com/)as a design reference for our own main page layout and aesthetics.

- Everyone from Saayam are requested to review the Saayam Onboarding Video ([Google Drive Link](https://drive.google.com/)) and provide feedback or suggestions for improvement.

</details>

<details>

<summary>Scrum Meeting - 4/17/2025</summary>


## Attendees: 

- Rao Bhethanabotla
- Manoj Mullapudi
- Dmitrii Zagorodnikov
- Sreeja Tudhigeni
- Viswadha k
- Saketh Reddy Chappidi
- Aatish Kayyath
- Sohail
- Abhinav Nehra
- Sai Krishna
- Kiran K V
- Aryan Wagh
- Teja
- Praneetha Kamarajugadda
- Keerthi Mandadapu
- Ganesh
- Sugandha Agrawal
- Rashmi Bilaskar
- Uday Sujith
- Saketh
- Lal Reddy Indla
- Shashank Banala
- Viswadha


## Fraud Monitoring:
- It is mandatory to track user Last Login details, physical location, and IP address for security and fraud check purposes.

## AWS S3 Data Storage:
- All observed data should be stored under Virginia - Private bucket.
- Web application data specific to Virginia and Ireland can be stored in Public buckets.
- All other data must strictly be stored in Private buckets only.

## AWS Region Usage:
- Team members should access AWS using only the North Virginia or Ireland regions/views.
- Any other AWS region instances must be identified and removed by the Dec-SecOps team.

## Project Tracker Monitoring:
- All Leads and Managers are requested to closely monitor and close issues in the Kanban Project Tracker.
- Ensure active tracking of volunteers as part of ongoing project management.

**Note:**
"If something is free, there's usually no limitation on its usage. However, since the above activities incur costs, it is important to enforce limitations and best practices."

</details>

<details>

<summary>Scrum Meeting - 4/10/2025</summary>


.5 MVP Static Pages  - identify mistakes in pages & receive feedback 
[sayaamforall.org](http://sayaamforall.org/) (developing home page)

Architecture:
Moving javascript bundle to s3

How are you developing application at sayaam for all ?
GitHub devsecops
2 regions - North Virginia & Ireland 

In webapp javascript stays in one place

2 Goals for test-salaam.netflify.app
- [ ] Impress users who visit the page (Inform users about the organization- what we are good at & what we do)
- [ ] Receive donations & join the organization

Tasks to do:
0.5 MVP Markups 
The YouTube video playing at the home page - https://www.youtube.com/watch?v=9CBLVoSSuwM&ab_channel=AlgoWorld

Marketing required at home page:
- [ ] A good logo 
- [ ] Convert into a more interactive page


Toolbar is not clearly visible at the contact page:

</details>

<details>

<summary>Scrum Meeting - 4/10/2025</summary>

### Attendees:  


### Key Meeting Notes:
- Need a page to show Metrix, not needed for 0.5 MVP, but needed for MVP 
- Hide - join the community (login page) button for now  
- When super admin or admin logged in page, they have to see the issues on priority 
- For all 10 languages Including audio and video needs to be tested, and the entire UI should be tested in all languages 
- Admins and Super Admins dashboards should see both internal and external numbers and others should see only external numbers
- Admins should have one more tab for preferences and preferences tab will have multiple options
