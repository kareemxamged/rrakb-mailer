# Email campaign system

A dashboard where a small team writes its email campaigns, sends them slowly, and reads the replies. I built it for a client between January and May 2026. It works in Arabic and English and is in use today, behind a login.

## The problem

Send thousands of emails from one address in an hour and they start landing in spam. After that, the ordinary emails from the same address suffer too. So this system is slow on purpose.

## What happens to one campaign

1. Someone writes the email in the editor or starts from a saved template. An AI helper can suggest a first version, and a person edits it.
2. Every recipient becomes one row in a queue. A worker takes one row at a time.
3. If the mail service says "too fast", that email goes back to the queue and waits half an hour.
4. Delivered, bounced, opened or marked as spam: the status comes back and shows next to each email.
5. Replies appear in an inbox on the same dashboard.

A campaign can be paused halfway and picked up later.

## Tools and reasons

**A queue in PostgreSQL.** The database already holds the campaigns, so the queue lives beside them. A row is locked while it is being sent, so two workers cannot send the same email twice.

**Resend.** It sends the mail and reports back what happened to it. Each report is signed, and the signature is checked before the status changes.

**IMAP for replies.** People answer to a normal mailbox. The dashboard reads that mailbox and shows the replies next to the campaigns.

**Next.js, React and TypeScript.** The screens and the server routes are one project, which is easier for one person to look after.

**Gemini for first drafts.** If one model is busy, the request tries the next one.

## What is not here

The code belongs to the client, and so do the screens, so this page has no pictures. [`structure/queue.md`](structure/queue.md) draws the path of one email. I can explain any part of it on a call.

Kareem Amged, [kareemamgad.com](https://kareemamgad.com), kareem@kareemamgad.com
