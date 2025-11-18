Time: 40 minutes
Presenter: Rao K Bhethanabotla

### System Architecture & User Roles

1. The platform connects four main actors: beneficiaries (people who need help), volunteers (who provide help), organizations (for-profit/non-profit that can assist with larger tasks), and donors (who provide funding).
2. The system has five different dashboards corresponding to different user roles within the application.
3. The platform currently supports six help categories including education support, food and essentials, with plans to expand in future releases.

### Application Features & Workflow

1. Beneficiaries can create help requests in specific categories through the beneficiary dashboard.
2. When a help request is submitted, the system tries to find matching volunteers.
3. If volunteers determine they can't handle a request, they can connect beneficiaries with appropriate organizations.
4. Emergency contact information is provided for urgent situations where beneficiaries can't wait for volunteer matching.
5. The platform includes LLM-based support (generative AI) to provide automated assistance.

### Technical Architecture

1. The system uses a cloud-native architecture with microservices.
2. Data engineering teams crawl the web to collect organization information and categorize it to match help categories.
3. Python-based APIs return organization information to the frontend when requested.
4. The platform has separate development and production sites, with internal team members using the development site.
5. Authentication is handled through signup, OTP verification, and login processes.
6. A mobile application is planned for the next release after the current web application.

### Dashboard Development

1. Admin and Super Admin dashboards provide analytics capabilities to monitor:
    - Organization performance
    - Infrastructure issues in AWS cloud
    - Google Analytics data
2. The analytics tab should be prioritized to immediately highlight critical issues (like database failures) that need urgent attention.
3. Super Admin dashboard and Admin dashboard currently have similar content but may be differentiated.

### Project Management Process

1. Business Analysts are responsible for getting features implemented end-to-end, coordinating with frontend, backend, database, and QA teams.
2. Product Managers represent end users and provide feedback on features and functionality.
3. Teams use GitHub for task management with Kanban boards to track progress.
4. New team members can either pick up tasks from the "To Do" column or join existing team members to learn.
5. Documentation is maintained in wiki pages, though team member information is sometimes outdated due to turnover.

### Action Items

1. Virat to work on the next set of help categories for future releases.
2. Product managers to fix filters on the analytics tab (should only appear under "all requests").
3. Bhavna to create a GitHub task for the super admin dashboard work, identify all team members involved, and establish ETAs.
4. Team to complete analytics tabs for admin dashboards with infrastructure metrics as the first priority.
5. Business analyst team to provide final ETA for release (potentially mid-January instead of December 19th).