# Ticket 07: Account Locked

- **Ticket ID:** #868497
- **Title:** My account is locked
- **Reporter / Department:** Nimal Perera / Accounts and Access
- **Category / Priority / SLA:** Account lock / Emergency / Critical (4 hours)
- **Opened / Closed:** 12/11/26 4:24 PM / 12/11/26 4:37 PM
- **Time to resolve:** 13 minutes (within SLA, due 12/14/26 11:24 AM)
- **Assigned to:** Tier1 Agent

## User reported
"I tried to log in but my account is locked. I cannot access my account at all. Please help urgently."

## Steps taken
1. Reproduced on `client-ubuntu`: `sudo adduser testuser`, `sudo passwd -l testuser`, then `sudo passwd -S testuser` showed status `L` (locked).
2. Ticket created from the customer portal and routed to Accounts and Access with Emergency priority and Critical SLA by the Account lock help topic.
3. Assigned to Tier1 Agent and posted an internal note with the account lock check plan.
4. `sudo passwd -S testuser`: status `L`, which confirms the account is locked.
5. Fix: `sudo passwd -u testuser` unlocked the account.
6. `sudo passwd -S testuser`: status `P`, the account has a usable password again.
7. Replied to the user and closed the ticket.

## Root cause
The account's password was locked (status `L`), so the user could not log in. It was locked in this lab with `passwd -l`. It is not a password or system fault.

## Resolution
Unlocked the account with `passwd -u` and confirmed the status changed from `L` to `P`. Replied to the user and closed the ticket within the SLA.

## Prevention / follow-up
- Verify the user's identity (employee ID, manager confirmation) before unlocking an account.
- Find out why the account was locked, for example repeated wrong passwords, before unlocking it.
- If locks keep happening, review the lockout policy and check the logs for suspicious login attempts.
- Ask the user to contact the helpdesk if the account locks again.

## Screenshots
- ![reproduce](../screenshots/ticket-07-reproduce.png)
- ![created](../screenshots/ticket-07-created.png)
- ![note](../screenshots/ticket-07-note.png)
- ![diagnose](../screenshots/ticket-07-diagnose.png)
- ![resolve](../screenshots/ticket-07-resolve.png)
- ![closed](../screenshots/ticket-07-closed.png)
