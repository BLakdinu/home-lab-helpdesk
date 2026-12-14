# Ticket 08: Email Client Cannot Connect

- **Ticket ID:** #475955
- **Title:** Email client cannot connect
- **Reporter / Department:** Kamal Silva / Software Support
- **Category / Priority / SLA:** Email Issue / Low / Normal (24 hours)
- **Opened / Closed:** 12/11/26 9:32 PM / 12/12/26 9:04 AM
- **Time to resolve:** 11 hours 32 minutes (within SLA, due 12/16/26 2:00 PM)
- **Assigned to:** Tier1 Agent

## User reported
"My email program shows a connection error and I cannot receive my emails. It stopped working today after I changed the mail server settings."

## Steps taken
1. Reproduced on `client-ubuntu`: `nc -zv -4 -w 5 imap.gmail.com 143` timed out on both server addresses, so port 143 cannot be reached from this network.
2. Ticket created from the customer portal and routed to Software Support by the Email Issue help topic.
3. Assigned to Tier1 Agent and posted an internal note with the email connection check plan.
4. Compared the two IMAP ports with `nc`: port 143 timed out, port 993 (`tcp/imaps`) succeeded.
5. Fix: told the user to change the incoming mail server settings to `imap.gmail.com`, port 993, with SSL/TLS, and to use an app password if two-step verification is on.
6. `nc -zv -4 -w 5 imap.gmail.com 993`: `Connection ... succeeded!`, which confirms the correct port is reachable from the user's network.
7. Replied to the user and closed the ticket.

## Root cause
The email program was set to port 143, which cannot be reached from this network. The secure IMAP port 993 works, so the fault was a wrong port in the user's mail client settings, not a network or server outage.

## Resolution
Gave the user the correct settings (`imap.gmail.com`, port 993, SSL/TLS) and confirmed port 993 is reachable with `nc -zv`. Replied to the user and closed the ticket within the SLA. (The port test checks the connection only, it does not log in to a mailbox.)

## Prevention / follow-up
- For email connection errors, test the mail server ports from the user's computer with `nc -zv` before changing anything else.
- Keep a short guide with the correct server name, port and security type for the company mail.
- Remind users that accounts with two-step verification need an app password in mail clients.
- Ask the user to reply if the error remains, then check the account settings and credentials.

## Screenshots
- ![reproduce](../screenshots/ticket-08-reproduce.png)
- ![created](../screenshots/ticket-08-created.png)
- ![note](../screenshots/ticket-08-note.png)
- ![diagnose](../screenshots/ticket-08-diagnose.png)
- ![resolve](../screenshots/ticket-08-resolve.png)
- ![closed](../screenshots/ticket-08-closed.png)
