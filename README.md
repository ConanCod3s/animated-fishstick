# AquaGuard

AquaGuard is an AI-integrated aquarium monitoring application developed as part of the University of Maryland Global Campus (UMGC) Computer Science Capstone. The application helps aquarium owners monitor water conditions, identify potential problems, and make informed aquarium care decisions. Approved users can view a shared dashboard of all team tanks, monitor simulated water parameters such as temperature, pH, and ammonia, and manage their own tank. An integrated AI assistant provides tank-specific explanations of water conditions and potential next steps. The application also supports anomaly warnings and human escalation through a ticketing feature.

**Live Application:** [AquaGuard](https://aquaguard-ai-worker.conancod3s.workers.dev/)

**Version:** v1.1.3

## Project Scope

AquaGuard delivers a minimum viable product (MVP) focused on the following capabilities:

- A protected web application with Firebase Authentication and an email allowlist.
- A shared aquarium dashboard where approved users can view all team tanks, create and manage multiple tanks of their own, and modify or simulate only the tanks they own.
- Simulated water parameter readings with real-time dashboard updates and session-based historical reading charts in the simulation view.
- Selectable Fahrenheit and Celsius temperature units for display and data entry.
- Simulation-generated anomaly warnings visible to all approved users, with warning dismissal restricted to the respective tank owner.
- An AI chat assistant that uses the selected tank's current Firestore data to explain water conditions and provide guidance in plain language.
- Human escalation through a ticketing feature that supports AI-initiated and user-requested escalation, with ticket creation restricted to the respective tank owner.

The project scope does not include physical aquarium hardware integration, predictive analytics, autonomous maintenance, or a comprehensive species-specific database. Independent threshold evaluation, user feedback collection, and representative-facing ticket management are deferred enhancements. These boundaries keep the application focused on aquarium monitoring, AI-assisted interpretation, and controlled user interactions.

## Architecture

| Area | Technology | Purpose |
| --- | --- | --- |
| User interface | React, Vite, Material UI, and MUI X Charts | Dashboard, tank cards, water parameter readings, simulation charts, and chat |
| Site hosting | Cloudflare Workers Static Assets | Public HTTPS website alongside the API |
| API backend | Cloudflare Worker | API endpoints, request validation, authorized data retrieval, AI response processing, escalation handling, and ticket creation |
| AI | Cloudflare Workers AI with Gemma 4 26B A4B | Conversational explanations of tank readings, aquarium care guidance, and escalation recommendations |
| Database | Cloud Firestore | Tank information, current readings, simulation baselines, warning states, user profiles, email allowlist, and support tickets |
| Authentication | Firebase Authentication | User registration, sign-in, and ID token issuance |
| Registration backend | Firebase Cloud Functions | Email allowlist validation, approved user profile creation, and removal of unauthorized registration accounts |
| Authorization | Firestore Security Rules and Cloudflare Worker | Approved-user access, tank ownership restrictions, and authorization of API requests and ticket creation |
| Source control and continuous integration | GitHub and GitHub Actions | Version control, automated testing, linting, build validation, Worker bundle validation, and test coverage artifacts |
| Continuous deployment | Cloudflare Git integration | Automated deployment of the Cloudflare Worker and frontend; Firebase Cloud Functions are deployed separately |
| Monitoring | Cloudflare Workers observability and Analytics Engine | Invocation logging and AI usage tracking |

AquaGuard uses a serverless architecture that combines React and Cloudflare for the frontend, API, and AI layer, with Firebase providing authentication, registration processing, and Firestore database services. The architecture separates user interface functionality, application processing, AI inference, and data storage. Historical simulation readings are maintained in local React state rather than persisted in Firestore. This approach eliminates the need to maintain a traditional application server or locally hosted language model. The rationale and tradeoffs behind these technology choices are discussed in the Design Alternatives Considered section.

### System Architecture Diagram

![AquaGuard System Architecture](docs/AquaGuard_Final_Architecture-FINAL.png)

## Design Alternatives Considered

| Option | Decision |
| --- | --- |
| Firestore vs. Realtime Database | Firestore supports structured tank documents while still supporting real-time listeners. |
| Workers AI vs. Gemini API | Workers AI keeps the AI integration inside Cloudflare. |
| OpenRouter free models | A possible alternative, but it adds another platform, key, and external quota. |
| Ollama or LM Studio | Useful locally, but a public demo would need an always-available model server. |
| River | Useful for streaming ML and anomaly detection, but unnecessary for this conversational MVP. |

## Data Flow

```text
React frontend
├── Firebase Authentication
│   ├── User registration → Firebase Cloud Functions
│   │   ├── Firestore email allowlist validation
│   │   ├── Approved user profile creation
│   │   └── Unauthorized account removal
│   └── User sign-in and ID token issuance
├── Firebase SDK ↔ Cloud Firestore
│   ├── Approved user profile retrieval
│   ├── Live tank and support ticket subscriptions
│   └── Authorized tank and simulation writes
├── Simulation and monitoring
│   ├── Simulated water parameter readings
│   ├── Simulation-generated warning states
│   └── Session-based reading history
└── Cloudflare Worker
    ├── Request validation and ID token decoding
    ├── Authenticated Firestore user profile retrieval
    ├── Approved-user verification
    ├── Authenticated Firestore tank data retrieval
    ├── Workers AI request and response
    ├── Escalation processing and authorized ticket creation
    └── Response returned to React frontend
```

The React frontend uses Firebase Authentication to establish the user's identity and the Firebase SDK for live dashboard subscriptions and authorized tank and simulation writes. When a new account is created, a Firebase Cloud Functions trigger checks the email allowlist and either creates an approved user profile or removes the unauthorized authentication account. When a user sends a chat message, the Cloudflare Worker decodes the user's Firebase ID token and uses that same token in authenticated Firestore requests to verify the user's approval status and retrieve the selected tank's data. Firebase validates the token during these requests, while Firestore Security Rules enforce data access restrictions.

The Worker prepares the AI request using the retrieved tank information, current readings, tank status, and user question. The generated response is processed by the Worker and returned to the frontend. When escalation is required by the AI or confirmed by the user, the Worker processes the escalation and creates a support ticket if the requesting user owns the tank, subject to Firestore Security Rules. The AI model does not have direct database access. Warning states are generated by the simulation and displayed by the frontend rather than determined by independent threshold evaluation or the AI model.

## Authentication and Authorization

The application requires login before any aquarium data is shown. Firebase Authentication handles email-and-password registration and sign-in. When a new account is created, a Firebase Cloud Functions trigger checks the Firestore email allowlist. If the email is allowlisted, the function creates an approved user profile in Firestore. Otherwise, the newly created authentication account is removed.

Access controls are applied at four levels:

1. The frontend authentication flow checks for an approved user profile before displaying aquarium data.
2. Firebase Cloud Functions enforce registration eligibility through the email allowlist.
3. Firestore Security Rules enforce approved-user access and tank ownership restrictions.
4. The Cloudflare Worker checks the requesting user's approval status before processing AI chat and support ticket requests.

The frontend check controls what users see, while Firebase Cloud Functions, Firestore Security Rules, and the Cloudflare Worker provide the enforced access controls.

The Cloudflare Worker decodes the user's Firebase ID token and uses that same token to retrieve the corresponding user profile from Firestore. Firebase validates the token during the authenticated Firestore request, while Firestore Security Rules enforce data access restrictions. The Worker denies access if the user's approval status cannot be confirmed.

All approved users can view every tank, use the AI chat feature, and view existing support tickets. Approved users can create and manage multiple tanks of their own. Only the respective tank owner can modify tank details, start, stop, or reset its simulation, inject an anomaly, dismiss its warnings, or delete the tank. Support ticket creation is restricted to approved tank owners, with request validation performed by the Worker and access restrictions enforced by Firestore Security Rules. Existing support tickets cannot be updated or deleted through the application.

## Simulated Readings

AquaGuard uses simulated water parameter readings and does not require physical aquarium hardware. When the tank owner starts a simulation:

- The application generates small variations around baseline water parameter readings at five-second intervals.
- Each scheduled update has a 5% probability of generating one of three anomaly types: an ammonia increase of 0.5 ppm, a temperature increase of 5°F, or a pH increase of 1, capped at 14.
- Simulation-generated anomalies set the tank status to Warning and activate a pending warning indicator. Subsequent normal updates return the tank status to Normal, but the warning indicator remains until dismissed by the tank owner.
- Firestore listeners automatically update the readings displayed to approved users.
- An **Inject Anomaly** button allows the tank owner to manually trigger an anomaly for testing and demonstration purposes.
- Session-based historical readings are maintained in local React state, with a maximum of 20 entries available for chart visualization.
- The **Reset** button stops the simulation, restores baseline readings, returns the tank status to Normal, and resets the local reading history. Pending warnings are not cleared and still require owner dismissal.
- The simulation stops when its controlling browser session closes.

Temperature readings are stored in Fahrenheit, with selectable Fahrenheit and Celsius units for display and data entry. The selected temperature unit is retained locally in the user's browser.

The simulation prevents overlapping updates within an individual simulation instance but does not enforce exclusive control across multiple browser sessions. Other approved users can view the same readings but cannot modify another user's tank. Warning indicators are generated by simulation events rather than independent threshold evaluation. Dismissing a warning clears the pending warning indicator without changing the current readings or tank status.

## AI Chat Flow

1. An approved user, whether the tank owner or another approved user, selects a tank and asks a question such as, "What do my current water parameter readings indicate?"
2. The Cloudflare Worker decodes the user's Firebase ID token and retrieves the corresponding user profile through an authenticated Firestore request. Firebase validates the token, and the Worker verifies the user's approval status before processing the chat request.
3. The Worker validates the chat request and retrieves the selected tank's current data from Firestore using the user's Firebase ID token.
4. The Worker sends the tank information, current water parameter readings, tank status, and user question to the AI model through Cloudflare Workers AI.
5. The AI model generates a conversational response, possible next steps, and a structured escalation decision.
6. The Worker validates the AI response and escalation decision, processes any applicable escalation actions, and returns the response to the frontend.

AI chat runs only after user interaction and does not make automatic requests. If the AI response is missing or invalid, the Worker returns an error (HTTP 502), while unexpected processing failures return HTTP 503. The chat interface displays an error message without interrupting the application's independent tank monitoring functionality. No application-level timeout is configured for AI requests.

The AI model receives selected tank information retrieved by the Worker and does not have direct access to Firestore. AI-generated guidance has not been independently validated against authoritative aquarium care standards. AI output is informational and does not replace professional aquarium care guidance. When additional assistance is needed, the application supports ticket creation through the process described in the Human Escalation section.

## Human Escalation

AquaGuard supports human escalation through a ticketing feature integrated with the AI assistant. The interface provides **Chat** and **Tickets** tabs for AI interaction and access to ticket information. All approved users can use AI chat and view existing support tickets, but only the respective tank owner can initiate ticket creation.

### Escalation Decisions

The Worker requests a structured JSON escalation decision from the AI and validates the returned decision. The supported decision types are:

| Decision | Behavior |
| --- | --- |
| `none` | Continues the AI conversation without creating a support ticket. |
| `ai_required` | Automatically creates a support ticket when the requesting user owns the selected tank, subject to authorization and validation. |
| `user_requested` | Prompts the tank owner to confirm or decline escalation if a support ticket does not already exist. |

When a tank owner requests human assistance and no ticket exists, the application displays **Yes, escalate** and **No, continue chat**. If the owner confirms escalation, the application submits a request to `POST /tickets/confirm`.

When escalation is requested or recommended for a non-owner, the application indicates that escalation is unavailable. If ticket creation fails during AI-required escalation, the application still returns the AI response and displays an error message indicating that the ticket could not be submitted.

### Ticket Creation and Management

The Worker uses the requesting user's Firebase ID token in authenticated Firestore requests to verify approval status and retrieve current tank data. Firebase validates the token during these requests. Tickets are stored at `supportTickets/{tankId}` using an atomic create operation rather than an upsert. If Firestore returns HTTP 409 because a ticket already exists, the Worker retrieves and returns the existing ticket with `created: false`, preventing duplicate ticket creation.

The Worker validates ticket information and applies field-length restrictions. Firestore Security Rules enforce approved-user access, tank ownership, and ticket creation restrictions while preventing ticket updates or deletions.

**The current MVP retains one support ticket per tank rather than creating a new ticket for each incident.** Tickets are created with a Pending status. Representative-facing ticket management, automated notifications, ticket assignment, closure, reopening, and human follow-up remain future enhancements. Ticket creation records a request for human assistance but does not guarantee that a representative has been notified or will respond.

### Ticket Information

Each support ticket contains the following information:

- Tank ID and name
- Requester's Firebase UID and display name
- Creation date and time
- Ticket status (`pending`)
- Escalation source (`ai_required` or `user_confirmed`, with the latter recorded when the tank owner confirms a `user_requested` escalation)
- User question
- Escalation reason
- AI-generated answer, when applicable
- Snapshot of temperature, pH, and ammonia readings

Ticket details appear in the selected tank's **Tickets** tab and are accessible to all approved users.

## Local Development

### Prerequisites

- Git
- Node.js 24 (recommended to match the CI environment and backend runtime)
- npm
- Firebase project access
- Cloudflare account and project access

### Repository Setup

Clone the AquaGuard repository and navigate to the project root:

```bash
git clone https://github.com/ConanCod3s/AquaGuard.git
cd AquaGuard
```

### Dependency Installation

From the repository root, install the dependencies for the root project, frontend, Firebase backend, and AI Worker:

```bash
npm run install:all
```

### Environment Configuration

Complete the Firebase and Cloudflare configuration described in the Installation Guide before running the application. The frontend requires Firebase client configuration and an AI Worker endpoint. The Cloudflare Worker requires the appropriate AI binding and system prompt configuration. The frontend uses `VITE_AI_WORKER_URL` to locate the AI Worker and defaults to `http://localhost:8787` when the variable is unset.

The Firebase project ID remains `animated-fishstick` despite the GitHub repository name change. Private credentials, secrets, and authentication tokens must be stored securely and must never be committed to the repository.

### Running the Application

From the repository root, start the React frontend and Cloudflare Worker development servers concurrently:

```bash
npm run dev
```

The Firebase Cloud Functions backend is not started by this command and must be configured and managed separately.

### Development Commands

Run the following commands from the repository root.

#### Code Formatting

```bash
npm run format
```

#### Automated Testing

```bash
npm --prefix Frontend test
npm --prefix Backend-JavaScript test
npm --prefix AI-Worker test
```

#### Linting

```bash
npm --prefix Frontend run lint
npm --prefix Backend-JavaScript run lint
```

#### Build and Worker Validation

```bash
npm --prefix Frontend run build
npm --prefix AI-Worker run check
```

#### Deployment

Production deployment of the frontend and Cloudflare Worker occurs automatically through Cloudflare Git integration. The following commands support manual deployment when needed. Firebase Cloud Functions are deployed separately:

```bash
npm run deploy
npm --prefix Backend-JavaScript run deploy
```

Deployment requires the appropriate service configuration, credentials, and permissions.

### Installation Guide

For detailed prerequisites, environment configuration, external service setup, backend startup, deployment, and troubleshooting instructions, refer to the Installation Guide.

[Installation Guide link pending completion.]

### User Manual

For step-by-step instructions on account access, aquarium monitoring, simulation controls, AI assistance, support ticket escalation, and troubleshooting, refer to the [AquaGuard User Manual](docs/AquaGuard_User_Manual.pdf).

### API Documentation

For details on API endpoints, authentication, request and response
formats, error handling, and support ticket escalation, refer to the
[API Documentation](./API.md).

## Team Roles and Contributions

### Gregory Chambers — Lead Architect and System Design

- Own the overall architecture diagram.
- Identify the frontend, backend, database, and AI modules.
- Show component communication, data flow, system boundaries, and external services.
- Coordinate with the other roles so the architecture remains consistent.
- Deliver the system architecture diagram.

### Joshua Cohen — Interface Designer and API Contracts

- Define how application components communicate.
- Specify API endpoints and component interfaces.
- Define JSON request and response formats.
- Document component methods, data types, validation rules, and error handling.
- Deliver the interface contracts and data structures.

### Rhyanna Bosch — Integration Lead and AI Architecture

- Plan how the AI feature connects to the system.
- Define what data is sent to the AI and what it returns.
- Document how AI failures or unavailable services are handled.
- Ensure AI integration does not interfere with normal application functions.
- Deliver the AI integration strategy in coordination with the architecture and interface contracts.

### Ronnie Allen — Interface Designer and API Contracts

- Define how application components communicate.
- Specify API endpoints and component interfaces.
- Define JSON request and response formats.
- Document component methods, data types, validation rules, and error handling.
- Deliver the interface contracts and data structures.

### Tiffany Mitchell — Integration Lead and Technical Documentation

- Developed and implemented an automated component test (`TankWarnings.test.cjs`) using Jest to verify warning visibility and owner-specific access to warning-clearing controls.
- Updated the Jest configuration to support component test discovery and verified successful execution of the full frontend test suite (13 tests across four suites at the time of the change).
- Participated in collaborative software development through GitHub, including automated test implementation (PR #42) and Alpha Release peer review (PR #33).
- Identified and documented a temperature unit inconsistency between the tank dashboard and tank detail page during Alpha Release testing.
- Authored the System Design Specification (SDS), consolidating the team's technical inputs into a comprehensive document covering system architecture, interface contracts, data structures, component interactions, and AI integration.
- Created the system architecture diagram using Draw.io, illustrating system components, interfaces, external services, system boundaries, and data flow.
- Conducted a comprehensive review of the React frontend, Firebase backend, AI Worker, Firestore Security Rules, and GitHub Actions workflow to verify consistency between the application implementation and project documentation.
- Reviewed and revised AquaGuard's README in preparation for the final release, incorporating verified technical information and identifying additional revisions required for documentation accuracy.
- Identified and documented discrepancies between the System Design Specification, README, and implemented application functionality.
- Developed and maintained a README revision tracker to organize required documentation corrections and track their verification and completion status.
- Developed and maintained the final portfolio documentation checklist and Technical Fact Sheet to support documentation accuracy, consistency, and rubric compliance.
- Reconciled source-code findings with developer-provided technical information to distinguish implemented functionality from deferred enhancements.
- Coordinated team deliverables, internal deadlines, documentation reviews, and technical verification requirements.

### Jesse Crowley — Database Architect and Backend Quality Assurance

- Design and document the Firebase Firestore data model.
- Define database collections, document structures, relationships, and data types.
- Develop and maintain the UML class diagram representing the system's data model.
- Document database constraints, validation requirements, and data organization.
- Configure backend testing and contribute to automated unit tests.
- Peer-review backend code and test cases to verify functionality and identify potential issues.
- Coordinate with team members to maintain consistency between the database, application components, and system architecture.
- Deliver the Firebase data model specification, UML class diagram, and backend testing contributions.

### Austin Bastion — Integration Lead and Software Quality Assurance

- Developed nine automated AI Worker tests covering authentication, request validation, approved-user access, successful AI responses, and failure handling.
- Integrated AI Worker testing into the GitHub Actions CI pipeline.
- Conducted peer review of the temperature conversion implementation.
- Reviewed frontend, backend, and AI integration functionality to identify security, reliability, and maintainability concerns.
- Created and reviewed GitHub issues covering authentication, tank ownership, Firestore integration, simulation controls, historical readings, documentation, and error handling.
- Addressed critical backend dependency vulnerabilities, reducing reported findings from 31 to 27 and eliminating both critical findings in the tested dependency remediation branch.
- Verified backend functionality through automated testing and reviewed outstanding technical debt for future development.
- Contributed to final release readiness through code review, dependency analysis, testing, and verification of implemented functionality.
- Authored and verified the API documentation, covering endpoint functionality, authentication, request and response formats, error handling, and support ticket escalation.

Peer review and collaboration were shared team responsibilities throughout the project, supporting consistency between the documentation, system architecture, code, and final application.

## References

- Cloudflare. (n.d.-a). *gemma-4-26b-a4b-it (Google).* Cloudflare Workers AI. Retrieved October 27, 2026, from <https://developers.cloudflare.com/workers-ai/models/gemma-4-26b-a4b-it/>
- Cloudflare. (n.d.-b). *React + Vite.* Cloudflare Workers. Retrieved October 27, 2026, from <https://developers.cloudflare.com/workers/framework-guides/web-apps/react/>
- Cloudflare. (2026a, October 8). *Cloudflare Workers.* <https://developers.cloudflare.com/workers/>
- Cloudflare. (2026b, November 25). *Limits.* Cloudflare Workers. <https://developers.cloudflare.com/workers/platform/limits/>
- Cloudflare. (2026c, November 18). *Pricing.* Cloudflare Workers AI. <https://developers.cloudflare.com/workers-ai/platform/pricing/>
- Firebase. (n.d.-a). *Cloud Functions for Firebase.* Retrieved December 1, 2026, from <https://firebase.google.com/docs/functions>
- Firebase. (n.d.-b). *Firebase Authentication.* Retrieved October 29, 2026, from <https://firebase.google.com/docs/auth>
- Firebase. (n.d.-c). *Get realtime updates with Cloud Firestore.* Retrieved October 29, 2026, from <https://firebase.google.com/docs/firestore/query-data/listen>
- Firebase. (n.d.-d). *Get started with Cloud Firestore Security Rules.* Retrieved October 29, 2026, from <https://firebase.google.com/docs/firestore/security/get-started>
- Firebase. (n.d.-e). *Usage and limits.* Retrieved October 27, 2026, from <https://firebase.google.com/docs/firestore/quotas>
- Firebase. (n.d.-f). *Use the Cloud Firestore REST API.* Retrieved October 27, 2026, from <https://firebase.google.com/docs/firestore/use-rest-api>
- GitHub. (n.d.). *GitHub Actions documentation.* Retrieved November 1, 2026, from <https://docs.github.com/en/actions>
- Jest. (n.d.-a). *Configuring Jest.* Retrieved November 1, 2026, from <https://jestjs.io/docs/configuration>
- Jest. (n.d.-b). *Getting started.* Retrieved November 1, 2026, from <https://jestjs.io/docs/getting-started>
- OpenRouter. (n.d.). *Models.* Retrieved October 27, 2026, from <https://openrouter.ai/models?order=top-weekly&output_modalities=text&variant=free>
- React. (n.d.). *React.* Retrieved November 1, 2026, from <https://react.dev/>
- Vite. (n.d.). *Getting started.* Retrieved November 1, 2026, from <https://vite.dev/guide/>>
