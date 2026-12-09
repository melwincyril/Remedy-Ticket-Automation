# Remedy Ticket Automation

Automated creation of **BMC Helix Remedy** incidents and work orders from emails received in a shared service desk mailbox, built as a **Microsoft Power Automate** cloud flow packaged in a Power Platform solution.

> **Status:** v1.0.0.0, validated against the Remedy **QA** environment. The Work Order payload is a draft and must be confirmed against the Remedy team's Work Order sample before production use (see [Known limitations](#known-limitations)).

---

## Overview

IT support requests that arrive by email are logged manually in Remedy. This flow removes that step. Every new email in the service desk shared mailbox is read, classified as an **Incident** or a **Work Order**, checked against the existing conversation to avoid duplicates, logged in Remedy through the REST API, and acknowledged to the requester on the same email thread with the ticket number.

## How it works

```
New email in shared mailbox (polled every minute)
        |
        v
Skip own mail, auto-replies, bounces, out-of-office
        |
        v
Clean the HTML body to plain text
        |
        v
Classify: score subject and body keywords
        |-- Incident ----+
        |-- Work Order --+--> Already ticketed for this thread? --yes--> stop
        |-- None --> stop                      |no
                                               v
                                    Remedy login (JWT) -> create ticket
                                               |
                          success -------------+------------- failure
                             |                                   |
          Reply on the same thread with ticket no.     Notify admin by email
          (fallback: normal email if reply fails)      with run link and Remedy response
                             |
          Move mail to the Automation folder
```

### Classification

Keywords are held in the `Config` action. A subject keyword counts **10** points and a body keyword counts **1** point, so the subject decides the ticket type and the body only breaks ties. Only the lead text of the body (text before the first `From:` / `Sent:` of quoted history, first 600 characters) is scored, so old thread content and signatures do not influence the result.

| Outcome | Condition |
|---|---|
| Incident | Incident score is higher than Work Order score |
| Work Order | Work Order score is higher than Incident score |
| Tie | Resolved by `TieBreak` in `Config` (default: Incident) |
| None | No keyword matched, or no subject keyword while `AllowBodyOnlyMatch` is `false`. No ticket is created |

### Duplicate and loop protection

- Mail sent by the shared mailbox itself, and subjects beginning with `Automatic reply`, `Undeliverable` or `Out of office`, are ignored.
- A ticket is not raised again when the email text carries a thread marker (`Remedy ref:`, `INC000`, `WO000`), or when the Sent Items folder already holds a confirmation on the same conversation.
- Confirmation replies include a `Remedy ref:` line so that follow-up replies on the thread are recognised.

### Error handling

- Remedy credentials are sent in actions with **secure inputs and outputs** enabled, so they do not appear in run history.
- If the Remedy call fails, the administrator receives a high-importance email with the sender, subject, decision, HTTP status of each step, the Remedy response and a direct link to the failed run.
- If the threaded reply fails, a standard email carrying the ticket number is sent instead.
- The requester profile lookup (Microsoft Entra ID) is optional; external senders fall back to default names.

## Repository structure

| Path | Description |
|---|---|
| `solution/RemedyEmailToIncident_1_0_0_0.zip` | Importable unmanaged Power Platform solution (flow plus connection references) |
| `flow/Remedy_Email_to_Incident_flow_definition.json` | Standalone flow definition, for review and version comparison |
| `docs/configuration.md` | Every setting in the `Config` action, and the environment-specific values to change |

## Prerequisites

- Power Automate with a licence that allows the **HTTP** action (premium connector).
- Connections for **Office 365 Outlook** and **Office 365 Users**.
- Access to the shared mailbox for the Office 365 Outlook connection.
- A Remedy service account permitted to create incidents (`HPD:IncidentInterface_Create`) and work orders (`WOI:WorkOrderInterface_Create`), and network access from Power Automate to the Remedy REST endpoint.

## Deployment

1. In [Power Apps](https://make.powerapps.com), open **Solutions > Import solution** and select `solution/RemedyEmailToIncident_1_0_0_0.zip`.
2. Map the two connection references (`gig_sharedoffice365`, `gig_sharedoffice365users`) to your connections.
3. Open the flow and update the **Config** action and the environment-specific values listed in [`docs/configuration.md`](docs/configuration.md).
4. Replace the placeholder `<REMEDY_SERVICE_ACCOUNT_PASSWORD>` in the `Remedy_login` and `Remedy_login_WO` actions (see [Security notes](#security-notes)).
5. Re-select the mailbox folders in the trigger, `Move_email_(V2)` and `Get_reply_mail` actions, as folder IDs are specific to each mailbox.
6. Turn the flow on and send a test email to the shared mailbox.

## Security notes

- **No credentials are stored in this repository.** The service-account password has been replaced with the placeholder `<REMEDY_SERVICE_ACCOUNT_PASSWORD>`.
- Recommended for production: store the password in **Azure Key Vault** and read it with the Key Vault connector, or in a Power Platform **environment variable of type secret**, instead of writing it into the HTTP action body.
- Use a dedicated least-privilege Remedy service account rather than an administrator account.
- Never commit exported flows without first searching them for passwords, tokens and keys.

## Known limitations

- The Work Order payload (`Create_Remedy_work_order`) is a **draft**. Field names follow the standard Helix Work Order form and need confirmation against the Remedy team's sample.
- Keyword classification is rule-based; unusual wording may need keywords added to `Config`.
- The trigger polls once a minute and runs one email at a time (concurrency 1) to protect the duplicate check.
- Attachments are not forwarded to Remedy.

## Technology

Microsoft Power Automate, Power Platform solutions, Office 365 Outlook and Users connectors, BMC Helix Remedy REST API (JWT authentication).

## Maintainer

Melwin Noronha, Godrej Industries Group
