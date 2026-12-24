# The path of one email

```mermaid
flowchart TD
  A[Campaign is saved] --> B[One row per recipient]
  B --> C{Is the campaign active?}
  C -- paused --> B
  C -- active --> D[Worker locks one row]
  D --> E[Mail service]
  E -- accepted --> F[Sent]
  E -- too fast --> G[Wait 30 minutes]
  G --> B
  E -- error --> H[Failed, reason saved]
  F --> I[Status report comes back]
  I --> J[Delivered, bounced, opened or spam]
```

## Folders

| Part | What it holds |
|---|---|
| Pages | Compose, contacts, templates, history, inbox, dashboard, users |
| Server routes | Queue, sending, inbox, AI drafts, reports from the mail service |
| Database | Campaigns, the queue, the log of sent emails, users and what each may do |
