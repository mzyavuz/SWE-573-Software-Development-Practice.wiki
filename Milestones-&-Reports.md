# Customer Presentation Milestone Report

## Demo Overview

My objective was to show the full, live workflow of Scenario 5. The demonstration started well:

*   I was logged in as "Alex" (Provider). (Before the demo)
*   "Alex" successfully posted an **Offer** by entering the title, description, estimated required hours, location (from map), availability (weekdays), and the tags of the offer.
*   After “Alex” added the offer, he searched for a Lifting Need from **Service Map.**
*   "Alex" found and **applied** for Zeynep's Need. ("Zeynep" posted a **Need** about Lifting furniture before. -mock service-)
*   I successfully logged in as “Zeynep” in a different browser.
*   "Zeynep" received the application in her messages and applications. Then she **approved** Alex from the detail page of her service.

**Outcome:** The demo failed immediately after the approval step. When "Alex" (Provider) attempted the next step (proposing a schedule), the application crashed due to a **"missing column (database) error."**(Proposition location was not found in the messages table**)** This blocked the rest of the scenario, including service completion and the TimeBank hour transfer. After this error, the demo was continued by explaining the next steps by explaining it verbally.

## Accomplishments

- The application is fully **containerized (Dockerized) and deployed** to a live environment.

## Implemented Functional Requirements:

### User Management:

*   **UR-3 User Authentication:** This was successful. Both "Alex" (Provider) and "Zeynep" (Consumer) were able to log in to the system.

### Service Map:

*   **SM-1 Service Creation:** This was fully successful. A logged-in user (Alex) created an "Offer," and another user (Zeynep) created a "Need".
*   **SM-2 Service Attributes:** This is implicitly successful. The system was able to capture the necessary attributes (title, description, etc.) to create the services.
*   **SM-5 Search and Filtering:** This was successful. The Provider (Alex) was able to search for and find the "Need" posted by Zeynep.
*   **SM-6 Provider Application:** This was successful. The Provider was able to view the "Need" and submit an application to fulfill it.
*   **SM-7.1 Application Review & Acceptance:** This was successful. The Consumer (Zeynep) was able to review the application (on the applications page and in messages) and select/accept the Provider (Alex).

## Partially Implemented Requirements

This is where the demo encountered the failure.

*   **SM-9 Automated Private Messaging:** This is **partially complete**.
    *   **What worked:** The system *did* create a channel, as Zeynep was able to see the application in her "messages". This indicates the trigger for channel creation upon application (or acceptance) is functioning.
    *   **What failed:** The *next logical action* within that messaging channel (Alex's "propose schedule") failed. This is the source of the database error.
*   **SM-8 Status Flow:** The flow was successfully demonstrated from "Open" to "Provider Selected". The database error blocked the transition to "In Progress".
*   **TimeBank Currency System (Section 3):** All requirements in this section (TCS-3, TCS-5) were **blocked** by the database error. The workflow could not proceed to the point of completion and hour transfer

## Known Missing Components (Out of Scope for Demo)

*   **Section 4: Semantic Tag System:** Only STS-1 (Tag Association) and STS-2 (User-Generated Tags) were implicitly used. (When Alex enters the tag of the offer, and when he searches for a need by using “Lift” word/tag) The admin component (STS-3 Admin Tag Management) is missing.
*   **Section 5: Community Forums:** CF-1 was not included.
*   **Section 6: Administration & Moderation:** The entire Admin Panel (AM-1, AM-2, AM-3, AM-4) is a known missing component.

## Use of AI

My use of AI was strictly as a **development tool** to accelerate coding and debugging, with GitHub Copilot as my primary assistant.

My AI-assisted workflow broke down into three main tasks:

1.  **Code Generation & Scaffolding:** I used Copilot to significantly speed up the creation of repetitive, boilerplate code. This was most effective for:
    *   **Backend:** Generating initial endpoints, scaffolding database migration scripts, and writing database queries.
    *   **Frontend:** Creating the basic structure for UI components and writing logic for state management (like handling the TimeBank balance updates).
2.  **Debugging & Refactoring:** This was the most valuable use. When I encountered bugs or complex logic, I used Copilot as a "rubber duck" that could talk back.
    *   It helped identify issues in my dual-confirmation workflow.
    *   It suggested more efficient ways to handle logic (e.g., time formatting, state transitions).
    *   It helped me refactor complex functions into cleaner, more maintainable code.
3.  **Prototyping:** Copilot allowed me to quickly test new ideas. For example, when building the "propose schedule" feature, I could ask it to generate the initial form and API call, allowing me to see if the idea worked before committing to the final code.

**Overall Lesson:** My collaboration with AI was as a **pair-programmer**". It automated repetitive tasks, helped me fix bugs faster, and allowed me to focus on the core business logic of the TimeBank. It was an accelerator, not a replacement for my own software design and logic.

## What Went Well?

*   **Deployment:** The application was fully containerized (Dockerized) and deployed to a live environment.
*   **User Management:** Both "Alex" (Provider) and "Zeynep" (Consumer) successfully logged in (validated UR-3 User Authentication).
*   **Service Creation:** An Offer (by Alex) and a Need (by Zeynep) were created, capturing necessary attributes (title, description, location, availability, tags) (validated SM-1 Service Creation, SM-2 Service Attributes).
*   **Service Map Workflow:** The Provider (Alex) was able to search for and find the Consumer's (Zeynep's) Need (validated SM-5 Search and Filtering).
*   **Application Flow (Only 1st step):** The Provider successfully submitted an application, and the Consumer successfully reviewed and **approved** it. The service status transitioned from "Open" to "**Provider Selected**" (validated SM-6 Provider Application, SM-7.1 Application Review & Acceptance, SM-8 Status Flow (Partially)).
*   **Messaging:** The system automatically created a private messaging channel upon application/acceptance, as Zeynep saw the application in her messages (validated SM-9 Automated Private Messaging (Partially)). (I didn’t show this part properly however it has been working)

## What Went Wrong?

A database schema change (migration) was introduced in a last-day code push to the live demo environment, but the migration itself was not executed. This led to a "missing column (database) error" due to a configuration mismatch between the deployed code and the live database schema.

I've identified three main reasons for this failure. They weren't just code issues; they were ***process*** issues.

1.  **Last-Minute Code Push:** I pushed new code changes to the deployed server on the same day as the representation. This new code likely included a database change (a migration) that I forgot to run on the live database. Pushing untested changes right before a demo was the primary technical mistake.
2.  **Vague Scenarios:** My scenario was not detailed enough. Scenario 5 is "Alex completes a moving-help request", but it doesn't list the *exact clicks* (e.g., "1. Alex clicks 'Propose Schedule'. 2. A modal appears..."). Because my "script" was vague, my testing was also vague, and I didn't have a clear path to follow or test against.
3.  **No Full Rehearsal:** This was the biggest mistake. After I pushed the final code, I didn't run a *full, end-to-end rehearsal* of the exact demo scenario. I only tested parts. If I had run the *entire* scenario from login to completion, I would have discovered the database bug myself, well before the presentation.

## Action Plan & Lessons Learned (Would I do differently?)

Based on my analysis, here are my immediate fixes and the new rules I'm setting for myself moving forward.

### Fixes

*   **Code:** Find the missing database migration script and apply it to the deployed server to add the required column. (Already done)
*   **Testing:** Run a *full* end-to-end test of the Scenarios on the live server to confirm the bug is fixed and the workflow is complete. (Especially before the day of representation)
*   **Documentation:** Update scenarios to be highly detailed. I will rewrite them to be step-by-step scripts that describe every user action and expected system response.

### Lessons Learned (My New Process)

1.  **Institute a "Code Freeze":** I will not push *any* new code to the demo environment for at least 24 hours before a presentation. The build must be stable.
2.  **Mandate a "Full Rehearsal":** The day before any demo, I will run through the *entire*, detailed script on the demo environment. This is a non-negotiable step to catch integration bugs like this one.
3.  **Known Gaps:** I also need to prioritize development for the missing **Admin Panel** (AM-1, AM-2, etc.), as this is a major un-built component of the requirements.

## Demo Representation

Alex Profile:
Creating Service page:
Offer Detail Page:
Service Map Page:
Need Detail Page:
Application of a service:Messages:
Applications (Need Owner View):
Need page with applications:
Progress Page (Owner of the need/Consumer View):
Progress Page (Applicant of the need/Provider View):Sending proposal:

I have got an error at that point and move on without demonstrations. (Since I have already fixed the error I cannot get a screenshot of the error.)I encountered an error at that stage, preventing me from including demonstrations. I cannot provide a screenshot of the error, as it has already been fixed.


# Work Plan for Last Customer Presentation

## Phase 1: Backend & Database (Nov 26 – Dec 2)

**Goal:** Establish the data structures and API endpoints so the frontend has data to consume.

### 1. Database Schema Updates
- **Forum Tables:** Create migrations for ForumCategories, Threads, and Comments based on the new FRs.
- **Admin Logs:** Create an AdminLog table to satisfy FR-11.11 (audit trail).
- **Flags/Reports:** Create a Report table linking users/content to a "reason" and "status" (Open/Resolved).

### 2. API Development (Admin)
- GET /api/admin/stats: Aggregate counts for users, active offers/needs, and pending reports.
- GET /api/admin/users: List users with status (Active/Banned/Warning).
- POST /api/admin/users/:id/action: Endpoint to Ban/Warn a user (FR-11.5, FR-11.6).
- GET /api/admin/reports: List all unresolved content reports.

### 3. API Development (Forum)
- GET /api/forum/categories: Fetch active categories.
- GET /api/forum/threads?category=X: List threads with pagination.
- POST /api/forum/threads: Create a new thread (requires Auth).
- POST /api/forum/threads/:id/comments: Add a comment to a thread.

## Phase 2: Frontend & Core UI (Dec 3 – Dec 5)

**Goal:** Specific UI components for the Dashboard and Forum.

### 1. Forum (The Commons) UI
- **Category List:** A simple navigation sidebar or card grid for Forum Categories.
- **Thread List Component:** Displays thread title, author, and "last active" timestamp.
- **Thread Detail View:** A page showing the main post followed by a list of comments.
- **Create Thread Modal/Page:** A simple form with a Title input and Text Area body.

## Phase 3: Integration, Security & Polish (Dec 6 – Dec 16)

**Goal:** Connect the pieces, secure the endpoints, and fix bugs.

### 1. Integration & Permissions
- **Role-Based Access Control (RBAC):** Ensure **only** users with role='admin' can access the /admin routes. If a normal user tries, redirect them to Home.
- **Forum Safety:** Implement the "Report" button on Forum threads/comments (FR-12.7).

### 2. Quality Assurance (QA)
- **Writing Detailed Scenario:** Develop a comprehensive, end-to-end test scenario for the entire system (Admin, Forum, and core features) to be used during final QA.
- **Test Scenario 6 (Admin):** Log in as Admin(Elizabeth), ban a test user, and verify they cannot log in.
- **Test Scenario 7 (Forum):** Create a thread as "Taylor," comment as "Alex," and verify the thread updates correctly.

### 3. Final Buffer (Dec 14-16)
- Reserve these two days for critical bug fixes and deployment preparation.(The app has been already deployed however some database migration problems might occur, test it before the demo.)
- Study the DEMO scenario that shows the system walkthrough and prepare for its rehearsal.

## Daily Schedule Overview

| Dates | Focus Area | Key Deliverables |
| :---: | :---: | :---: |
| **Nov 26 - Nov 28** | **DB & Models** | Migrations for Threads, Comments, AdminLogs run successfully. |
| **Nov 29 - Dec 2** | **API Logic** | Endpoints for Posting threads and Banning users are working in Postman. |
| **Dec 3 - Dec 5** | **Forum UI** | Users can View, Create, and Reply to threads in the browser. |
| **Dec 6 - Dec 7** | **Security/Polish** | "Report" button works; Non-admins are blocked from Admin panel. |
| **Dec 8 - Dec 13** | **QA Prep** | Writing Detailed Scenario |
| **Dec 14 - Dec 16** | **Testing/Deploy** **and Preparing Scenario** | Full system walkthrough; Deploy to staging/production. Rehearsal the scenario by implementing each step of it. |

