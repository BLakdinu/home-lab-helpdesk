# Ticket Summary Report

Nine support tickets were raised, worked and closed in the Home Lab Helpdesk (osTicket). Each fault was reproduced on a lab computer, then diagnosed, fixed and documented with screenshots.

## All tickets

| # | Ticket ID | Title | Category (Help Topic) | Department | Priority | SLA | Time to resolve | Assigned to |
|---|---|---|---|---|---|---|---|---|
| 1 | #975861 | Forgot my password | Password Reset | Accounts and Access | Normal | Normal (24 h) | 45 minutes | Tier1 |
| 2 | #567794 | No internet connection on my computer | No Internet | Network | High | High (8 h) | closed 8 minutes before the due date | Tier2 |
| 3 | #317468 | My computer is very slow | Slow Computer | Hardware Support | Normal | Normal (24 h) | 2 h 18 min | Tier1 |
| 4 | #289831 | Cannot print documents | Printer Issue | Hardware Support | Normal | Normal (24 h) | 11 minutes | Tier1 |
| 5 | #386334 | Internet is not working properly on my computer | No Internet | Network | High | High (8 h) | 14 minutes | Tier2 |
| 6 | #612185 | Cannot install software on my computer | Software Install | Software Support | Low | Low (72 h) | 1 h 6 min | Tier1 |
| 7 | #868497 | My account is locked | Account lock | Accounts and Access | Emergency | Critical (4 h) | 13 minutes | Tier1 |
| 8 | #475955 | Email client cannot connect | Email Issue | Software Support | Low | Normal (24 h) | 11 h 32 min | Tier1 |
| 9 | #413771 | Computer disk is almost full | Disk/Boot Issue | Hardware Support | Emergency | Critical (4 h) | 12 minutes | Tier1 |

Detailed write-ups are in the [tickets](../tickets/) folder.

## Tickets by department

| Department | Tickets |
|---|---|
| Hardware Support | 3 (tickets 3, 4, 9) |
| Network | 2 (tickets 2, 5) |
| Accounts and Access | 2 (tickets 1, 7) |
| Software Support | 2 (tickets 6, 8) |

## Tickets by priority

| Priority | Tickets |
|---|---|
| Emergency | 2 (tickets 7, 9) |
| High | 2 (tickets 2, 5) |
| Normal | 3 (tickets 1, 3, 4) |
| Low | 2 (tickets 6, 8) |

## SLA performance

All 9 tickets were closed before their SLA due date. The due date counts business hours, so a ticket can stay open for more than the SLA hours on the clock and still be within SLA.

## Root causes

| Root cause | Tickets |
|---|---|
| User action or account state (forgotten password, locked account, no admin rights, wrong mail port) | 1, 6, 7, 8 |
| Network configuration (missing default route, IPv6 not carried by the network) | 2, 5 |
| System resources and services (runaway processes, stopped Print Spooler, full disk) | 3, 4, 9 |

## Recommendations

- **Network faults:** check the IP address, default route, gateway, then DNS, in that order. Compare `ping` with `ping -4` to spot an IPv6 problem. Ask the network team to fix IPv6, which is the permanent fix.
- **Accounts:** verify the user's identity before every password reset or unlock, and never put passwords in a ticket. Force a password change after an admin reset.
- **Software requests:** do not give normal users admin rights. Install approved software for them and keep a list of approved software.
- **Email:** keep a short guide with the correct server, port and security type, and test ports with `nc -zv` before changing anything else.
- **Performance and disk:** monitor CPU load and disk usage, alert at about 80% disk use, and keep log rotation and a journal size limit in place.
- **Printing:** check the Print Spooler service first and keep it set to start automatically.

## Notes

- Faults were reproduced on purpose in a home lab, so times are lab times and not real user waiting times.
- Ticket 3 uses an extra screenshot (`ticket-03-resolve-top.png`) to show CPU use after the fix.
