# Ticket 01: Password Reset

- **Ticket ID:** #975861
- **Title:** Forgot my password
- **Reporter / Department:** Nimal Perera / Accounts and Access
- **Category / Priority / SLA:** Password Reset / Normal / Normal (24 hours)
- **Opened / Closed:** 12/9/26 1:13 PM / 12/9/26 1:58 PM
- **Time to resolve:** 45 minutes (within SLA, due 12/14/26 10:13 AM)
- **Assigned to:** Tier1 Agent

## User reported
"I cannot log in to my account. I forgot my password. Please help."

## Steps taken
1. Reproduced the scenario on `client-ubuntu`: `sudo adduser testuser`, then `id testuser` confirmed the account (uid=1001).
2. Ticket created from the customer portal and routed to Accounts and Access with Normal priority and Normal SLA by the Password Reset help topic.
3. Assigned to Tier1 Agent and posted an internal note with the identity verification step and the reset plan.
4. `sudo passwd testuser`: the first attempt failed ("passwords do not match", password unchanged), the second attempt succeeded.
5. `sudo chage -d 0 testuser`: forces a password change at the next login.
6. `sudo chage -l testuser`: Last password change, Password expires and Password inactive all show "password must be changed".
7. Replied to the user (no password in the ticket) and closed the ticket.

## Root cause
The user forgot their password. Not an account fault or a system fault.

## Resolution
Reset the password with `passwd` and set it to expire immediately with `chage -d 0`, so the user must choose a new password at the next login. Replied to the user and closed the ticket within the SLA.

## Prevention / follow-up
- Always verify the user's identity (employee ID, manager confirmation) before a reset.
- Never write the temporary password in the ticket. Share it through a separate secure channel.
- Force a password change at the next login after every admin reset.
- Consider a self-service password reset option to reduce these tickets.

## Screenshots
- ![reproduce](../screenshots/ticket-01-reproduce.png)
- ![created](../screenshots/ticket-01-created.png)
- ![assigned](../screenshots/ticket-01-assigned.png)
- ![fix](../screenshots/ticket-01-fix.png)
- ![closed](../screenshots/ticket-01-closed.png)
