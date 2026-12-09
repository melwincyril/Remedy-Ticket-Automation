# Configuration Guide

All tunable values live in the first action of the flow, **Config** (a Compose action). Change them there rather than inside individual actions.

## Connection and routing

| Key | Purpose |
|---|---|
| `RemedyBaseUrl` | Base URL of the Remedy REST API. Currently the **QA** instance; change when promoting to production. |
| `RemedyUsername` | Remedy service account used for the JWT login. |
| `SharedMailbox` | Shared mailbox monitored by the flow and used as sender for replies. |
| `AdminEmail` | Recipient of failure notifications. |

## Incident defaults

| Key | Description |
|---|---|
| `DefaultImpact`, `DefaultUrgency` | Impact and urgency for new incidents |
| `ServiceType`, `ReportedSource` | Service type and reported source |
| `IncidentStatus` | Initial status |
| `Company` | Company on the incident |
| `AssignedGroup`, `AssignedSupportCompany`, `AssignedSupportOrganization` | Initial assignment |
| `CategorizationTier1` to `CategorizationTier3` | Operational categorisation |

## Work order defaults

| Key | Description |
|---|---|
| `WOPriority`, `WOStatus`, `WOReportedSource` | Priority, status and source |
| `WOCompany`, `WOLocationCompany` | Company values (fallback when the sender's company cannot be derived) |
| `WOSupportCompany`, `WOSupportOrganization`, `WOSupportGroup`, `WOManagerGroup` | Support and manager group |
| `WOTier1` | Categorisation tier 1 |
| `RequesterFirstName`, `RequesterLastName` | Customer name used when the sender is not found in the directory |

## Sender company resolution

The customer and location company on a work order are resolved in this order:

1. `CompanyByDomain`: maps the sender's e-mail domain to the exact Remedy company name.
2. The company name in the sender's Microsoft Entra ID profile.
3. `WOCompany`.

Add one entry to `CompanyByDomain` for each business domain that should map to a different Remedy company.

## Classification and duplicate control

| Key | Description |
|---|---|
| `SubjectKeywords` | Words that indicate an incident (faults, errors, outages) |
| `WorkOrderKeywords` | Words that indicate a request (installation, access, onboarding) |
| `TieBreak` | `Incident` or `WorkOrder`, used when both scores are equal |
| `AllowBodyOnlyMatch` | `false` requires at least one keyword in the subject; `true` also accepts body-only matches |
| `ThreadMarkers` | Text patterns that show a ticket already exists for the thread |

Matching is case-insensitive. A subject keyword scores 10 points, a body keyword scores 1 point. Open the **Decision** action in run history to see why a mail was classified the way it was.

## Environment-specific items outside Config

These are not in `Config` and must be set after import:

| Item | Where | Action |
|---|---|---|
| Trigger folder | Trigger | Select the mailbox folder to monitor |
| Destination folder | `Move_email_(V2)`, `Move_email_(V2)_1` | Select the folder processed mail is moved to |
| Replies folder | `Get_reply_mail` | Select the Sent Items folder |
| Remedy password | `Remedy_login`, `Remedy_login_WO` | Replace `<REMEDY_SERVICE_ACCOUNT_PASSWORD>`; prefer Key Vault or a secret environment variable |

## Testing checklist

- Send an incident-style mail ("laptop not working") and confirm an `INC` number is returned in a threaded reply.
- Send a request-style mail ("need new mouse") and confirm a work order number is returned.
- Reply on the same thread and confirm **no** second ticket is created.
- Send a mail with no keywords and confirm it is ignored.
- Break the Remedy password temporarily and confirm the administrator is notified.
