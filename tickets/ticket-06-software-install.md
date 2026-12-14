# Ticket 06: Software Install (No Admin Rights)

- **Ticket ID:** #612185
- **Title:** Cannot install software on my computer
- **Reporter / Department:** Kamala Silva / Software Support
- **Category / Priority / SLA:** Software Install / Low / Low (72 hours)
- **Opened / Closed:** 12/11/26 2:53 PM / 12/11/26 3:59 PM
- **Time to resolve:** 1 hour 6 minutes (within SLA, due 12/23/26 2:53 PM)
- **Assigned to:** Tier1 Agent

## User reported
"I need the htop tool on my computer but I get a permission error when I try to install it. Please help."

## Steps taken
1. Reproduced on `client-ubuntu`: created a normal user with `sudo adduser tempuser`, switched with `su - tempuser`, then `sudo apt install htop` returned "tempuser is not in the sudoers file."
2. Ticket created from the customer portal and routed to Software Support with Low priority and Low SLA by the Software Install help topic.
3. Assigned to Tier1 Agent and posted an internal note with the permission check plan.
4. `groups tempuser`: `tempuser users`, so there is no `sudo` group.
5. `groups employee`: includes `sudo`, so the administrator account can install software.
6. Fix: as the administrator, `sudo apt install htop -y`. (htop had been removed first, so the install could be shown as a new package: 1 newly installed.)
7. `htop --version`: `htop 3.3.0`.
8. Replied to the user and closed the ticket.

## Root cause
The user's account is a normal account and is not in the `sudo` group, so it cannot install software. This is expected, secure behaviour and not a system fault.

## Resolution
Installed `htop` as an administrator instead of giving the user admin rights. Confirmed with `htop --version`. Replied to the user, explained that new software needs a ticket, and closed the ticket within the SLA.

## Prevention / follow-up
- Do not give normal users sudo rights just to install one tool. Install the software for them as an administrator.
- Check that the software request is approved (for example by a manager) before installing.
- Keep a list of approved software so common requests can be handled faster.
- Ask users to raise a ticket whenever they need new software.

## Screenshots
- ![reproduce](../screenshots/ticket-06-reproduce.png)
- ![created](../screenshots/ticket-06-created.png)
- ![note](../screenshots/ticket-06-note.png)
- ![diagnose](../screenshots/ticket-06-diagnose.png)
- ![resolve](../screenshots/ticket-06-resolve.png)
- ![closed](../screenshots/ticket-06-closed.png)
