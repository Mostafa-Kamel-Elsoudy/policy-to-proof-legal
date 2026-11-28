# Policy-to-Proof Scanner for Jira Service Management: documentation

Version 3.0.0. Read-only scanner for company-managed Jira Service Management change projects.

## What it does
- Reads a change project's workflows and statuses.
- Lists each route to an Implementing or Completed status that does not pass an approval status.
- Marks a route CONFIRMED when a real issue in your history took that route, and shows the evidence issue.
- Exports the result as Markdown, CSV or JSON.

## What it does not do
- It never edits workflows, issues, projects or permissions.
- It does not store customer data and sends nothing outside Atlassian.
- Its output is a review aid. It is not an audit opinion, a compliance certification or a guarantee.

## Set up
1. Install the app on your Jira Cloud site from the Atlassian Marketplace.
2. Open the app's admin page in Jira ("P2P Scanner (Read-Only)").
3. Enter the project key of a company-managed change project and run a scan.
4. Review the routes, open an evidence issue for any CONFIRMED route, and download the report.

## Permissions (Forge scopes)
- read:jira-work
- read:workflow:jira
- read:status:jira

The scan runs only for a site administrator. No write scopes are requested.

## Support
- Support portal (create a request): https://one-atlas-pdxc.atlassian.net/servicedesk/customer/portal/16
- Email: mostafa.k.career@gmail.com, during normal business hours (Cairo time).
- Response: within 24 hours for a request Atlassian identifies as critical, and within five business days for any other request. No other service level is offered. Same as section 5 of the Provider-Specific Terms.

## Legal
- Privacy policy: https://github.com/Mostafa-Kamel-Elsoudy/policy-to-proof-legal/blob/main/privacy.md
- Provider-Specific Terms: https://github.com/Mostafa-Kamel-Elsoudy/policy-to-proof-legal/blob/main/terms.md
- Standard End User Agreement: https://www.atlassian.com/licensing/marketplace/end-user-agreement-v1
