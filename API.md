# AquaGuard API Documentation

## Overview

The AquaGuard API runs on Cloudflare Workers and connects the frontend to Firebase Firestore and Cloudflare Workers AI. It provides aquarium-specific AI guidance and support ticket escalation. Tank management and simulation are handled separately by the frontend and Firebase.

## Base URL

- Production: `https://aquaguard-ai-worker.conancod3s.workers.dev`
- Local development (default): `http://localhost:8787`

Use the Worker URL configured for the current environment. The frontend uses `VITE_AI_WORKER_URL`. The production address is documented in the project README. The deployed health endpoint was verified successfully; however, live authenticated chat and support ticket creation were not independently verified during this documentation review.

## Authentication

The chat and ticket confirmation endpoints require a Firebase ID token and an approved user profile in Firestore.

```http
Authorization: Bearer <Firebase_ID_Token>
Content-Type: application/json
```

The Worker extracts the user ID from the token payload and forwards the token to Firestore for authenticated requests. Firestore performs token validation and applies its security rules. The Worker does not independently verify the token signature. The user profile must have `approved` set to `true`.

Approved users can request AI guidance for accessible tanks. Only the tank owner can create a support ticket. Never include real tokens in documentation, logs, or source control.

## Endpoints

| Method | Path | Description | Authentication |
| --- | --- | --- | --- |
| GET | `/health` | Check Worker availability | No |
| POST | `/chat` | Request aquarium guidance | Approved user |
| POST | `/tickets/confirm` | Confirm support ticket creation | Approved tank owner |
| OPTIONS | Any path | CORS preflight | No |

### GET /health

Returns a basic Worker health response. This endpoint does not check Firebase connectivity or AI model availability.

Example:

```bash
curl https://aquaguard-ai-worker.conancod3s.workers.dev/health
```

Response (`200 OK`):

```json
{
  "status": "ok"
}
```

### POST /chat

Submits a question about a selected aquarium. The Worker retrieves the current tank document from Firestore and sends its name, type, size, status, temperature, pH, and ammonia readings to the AI model (`@cf/google/gemma-4-26b-a4b-it`). Temperature is supplied in Fahrenheit and ammonia in ppm.

Request fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `message` | String | Yes | Nonempty question, up to 2,000 JavaScript UTF-16 code units after trimming |
| `tank` | Object | Yes | Selected tank reference |
| `tank.id` | String | Yes | Nonempty string, up to 1,500 JavaScript UTF-16 code units, without `/`; Firestore may impose additional document ID restrictions |

Example request:

```json
{
  "message": "How is my aquarium doing?",
  "tank": {
    "id": "tank-1"
  }
}
```

Additional client-supplied tank readings are not used as the authoritative readings. The Worker retrieves the tank from Firestore.

Example successful response (`200 OK`):

```json
{
  "response": "Your aquarium looks healthy.",
  "escalationUnavailable": false
}
```

AI-generated response text varies depending on the question and current readings.

#### Escalation behavior

The Worker validates the model's structured decision before returning a response. It requires a nonblank string `response`, an allowed `escalation` value, and a string `reason` (nonblank for escalation). The returned guidance is limited to 8,000 characters and the reason to 2,000. This validates structure, not the accuracy of aquarium advice. The internal escalation values are `none`, `user_requested`, and `ai_required`.

- `none`: Returns the AI guidance without creating a ticket.
- `user_requested`: Checks for an existing ticket. If none exists, returns a confirmation prompt. Only the owner can confirm.
- `ai_required`: Attempts to create a ticket automatically if the requester owns the tank. Nonowners receive guidance with `escalationUnavailable` set to `true`.

Example confirmation prompt for a tank owner (`200 OK`):

```json
{
  "response": "Do you want to escalate this issue to an AquaGuard representative?",
  "confirmationRequired": true,
  "escalationQuestion": "Can I speak to a human?",
  "escalationUnavailable": false
}
```

For a nonowner, `confirmationRequired` is `false` and `escalationUnavailable` is `true` when no existing ticket is found.

If a ticket already exists during user-requested escalation, the response includes `response` ("This tank already has a support ticket."), `ticket`, and `created: false`. This check occurs before the ownership-based confirmation prompt.

If automatic ticket creation fails, the API still returns `200 OK` with the AI guidance and an `escalationError` field:

```json
{
  "response": "Human assistance may be needed.",
  "escalationError": "Human help was requested but the ticket could not be submitted."
}
```

Clients should inspect response fields as well as HTTP status codes.

### POST /tickets/confirm

Creates a support ticket after an approved tank owner confirms a request for human review. This endpoint does not call the AI model. It does not require a previous `/chat` request or a server-issued confirmation identifier; the owner supplies `confirmEscalation: true` directly.

Request fields:

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `message` | String | Yes | Original question, up to 2,000 JavaScript UTF-16 code units after trimming |
| `tank` | Object | Yes | Selected tank reference |
| `tank.id` | String | Yes | Valid tank document ID, following the same rules as `/chat` |
| `confirmEscalation` | Boolean | Yes | Must be `true` |

Example request:

```json
{
  "message": "Can I speak to a human?",
  "tank": {
    "id": "tank-1"
  },
  "confirmEscalation": true
}
```

Example successful response (`200 OK`, illustrative values):

```json
{
  "response": "Request for human review has been submitted.",
  "ticket": {
    "id": "tank-1",
    "tankId": "tank-1",
    "tankName": "Test Tank",
    "requestedBy": "example-user",
    "requestedByDisplayName": "Example User",
    "status": "pending",
    "source": "user_confirmed",
    "question": "Can I speak to a human?",
    "reason": "Request for human review as has been requested.",
    "aiResponse": "",
    "readings": {
      "temperature": 77,
      "ph": 7.2,
      "ammonia": 0
    },
    "createdAt": "2026-12-04T12:00:00.000Z"
  },
  "created": true
}
```

If a ticket already exists, the endpoint returns `200 OK`, the existing ticket, `created: false`, and the message `There is already a support ticket for this tank.`

## Support ticket data

Tickets are stored in the Firestore `supportTickets` collection using the tank ID as the document ID. If Firestore reports a conflict during creation, the Worker retrieves the existing ticket instead of creating a duplicate.

| Field | Description |
| --- | --- |
| `id`, `tankId` | Tank identifier; `id` is added to the API response |
| `tankName` | Tank name, limited to 200 characters |
| `requestedBy` | Requesting user's ID |
| `requestedByDisplayName` | Display name from approved user profile |
| `status` | Initially `pending` |
| `source` | `user_confirmed` or `ai_required` |
| `question`, `reason` | Question and escalation reason, each limited to 2,000 characters |
| `aiResponse` | AI guidance, limited to 4,000 characters; empty for user-confirmed tickets |
| `readings` | Numeric temperature, pH, and ammonia values at creation |
| `createdAt` | Creation timestamp |

Ticket creation requires finite numeric readings. Automatic escalation returns the AI guidance along with `ticket` and `created` when successful.

## Error handling

Errors from the protected endpoints normally use a JSON object containing an `error` field.

| HTTP status | Error message | Condition |
| --- | --- | --- |
| 400 | Message and tank details are required | Invalid JSON, missing, blank, non-string or oversized message, or missing/falsy tank |
| 400 | A valid tank ID is required | Missing, empty, non-string, oversized tank ID, or ID containing `/` |
| 400 | Confirmation is required | Ticket confirmation is not boolean `true` |
| 401 | Unauthorized | Missing or empty Bearer token |
| 401 | Invalid token | Token payload cannot provide a user ID |
| 403 | User is not approved | Firestore user lookup returns a non-success HTTP status, or profile is not approved |
| 403 | Only the tank owner can create a ticket | Nonowner attempts ticket confirmation |
| 404 | Tank not found | Firestore returns 404 for the selected tank |
| 404 | Not found | Unsupported route or method; plain text response |
| 500 | AI prompt is not configured | Missing or blank system prompt |
| 502 | AquaGuard did not return an answer | AI response contains no answer |
| 502 | AquaGuard returned an invalid response. | AI output does not match the expected decision format |
| 503 | AquaGuard is unavailable. Please try again. | Unexpected exception, including network failures, non-404 tank lookup errors, or ticket confirmation storage failures |

Example error response (`401 Unauthorized`):

```json
{
  "error": "Unauthorized"
}
```

## Example authenticated request

PowerShell example (use an approved test account and an accessible test tank; keep the token private):

```powershell
$body = @{ message = "How is my aquarium doing?"; tank = @{ id = "tank-1" } } | ConvertTo-Json -Depth 3
Invoke-RestMethod -Method Post -Uri "http://localhost:8787/chat" `
  -Headers @{ Authorization = "Bearer $env:AQUAGUARD_ID_TOKEN" } `
  -ContentType "application/json" -Body $body
```

Set `AQUAGUARD_ID_TOKEN` securely in your local environment and replace `tank-1` with an existing test tank ID. A chat request can create a ticket if the AI determines escalation is required and the caller owns the tank. Use a designated test tank.

## CORS

The Worker responds to `OPTIONS` requests with an empty response and HTTP 200. CORS headers permit all origins (`*`), the `Authorization` and `Content-Type` headers, and the `GET`, `POST`, and `OPTIONS` methods. CORS does not replace authentication or authorization.

## Testing and verification

The API was reviewed against development commit `dc45c4b`.

### Running automated tests

Using Node.js 24, run the following commands from the repository root:

```powershell
npm.cmd --prefix AI-Worker ci
npm.cmd --prefix AI-Worker test
```

### Test coverage

The AI Worker includes nine automated tests covering:

- Health endpoint availability.
- Requests without authentication tokens.
- Malformed authentication tokens.
- Unsupported endpoints.
- Unapproved users.
- Missing messages.
- Missing tank details.
- Successful AI responses.
- Empty AI responses.

The tests use mocked Firebase and AI services to verify expected API
behavior without requiring a live database or AI model.

### Verification results

| Check | Result |
|---|---|
| Live health endpoint | Passed |
| Node.js version | 24 |
| Test suites | 1 of 1 passed |
| Automated tests | 9 of 9 passed |
| Test execution time | 0.566 seconds |

The deployed health endpoint was verified successfully. Live
authenticated chat and support ticket creation were not independently
verified during this documentation review.

## Current limitations

- AI guidance is based on the current stored tank readings and the submitted message. The endpoint does not accept conversation history.
- The API does not provide an explicit application-level AI request timeout.
- Support ticket creation does not guarantee that a human representative has been notified. Ticket assignment, resolution, and reopening are not exposed by this API.
- Only one support ticket document per tank is supported.
- The health endpoint checks the Worker response only, not downstream services.
- Additional automated tests for ticket confirmation, ownership enforcement, and escalation behavior would improve coverage. The nine existing tests do not cover these branches.
- The Worker does not implement explicit application-level rate limiting. Platform-level controls were not reviewed.

## Implementation references

- `AI-Worker/src/index.js`: Routing, authentication flow, request validation, and AI integration.
- `AI-Worker/src/tickets.js`: Firestore document access, ticket creation, and AI decision validation.
- `AI-Worker/src/index.test.js`: Automated Worker tests.

Documentation reviewed against the supplied Worker source and tests from development commit `dc45c4b`. Examples are illustrative, not captured live responses.
