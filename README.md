# Home Lab IT Helpdesk (osTicket)

A self-hosted IT helpdesk built in a home lab with osTicket, Ubuntu Server, Apache, MariaDB and PHP. I set up departments, help topics, SLA plans, agents and filters, then raised, worked and closed nine realistic support tickets and documented each one with the cause, the fix, prevention steps and screenshots.

## What I built

- **Helpdesk server:** osTicket 1.18.5 on Ubuntu Server 24.04 (LAMP stack) in a VirtualBox VM named `helpdesk-server`.
- **Client computer:** a second Ubuntu Server VM named `client-ubuntu`, used to reproduce user problems. It has a `client-clean` snapshot that I restored between tickets.
- **Helpdesk setup:**
  - 4 departments: Hardware Support, Software Support, Network, Accounts and Access
  - 7 custom help topics, each tied to a department, priority and SLA plan
  - 4 SLA plans: Critical (4 h), High (8 h), Normal (24 h), Low (72 h)
  - 2 agents (Tier 1 and Tier 2) with different roles
  - 5 canned responses and 1 ticket filter that routes tickets by keyword
  - 3 test users to act as employees

## Architecture

```
Windows laptop (browser)
   |  http://<server-ip>/osticket/      customer portal (employees)
   |  http://<server-ip>/osticket/scp/  staff panel (agents)
   v
VirtualBox
   |- helpdesk-server  Ubuntu Server 24.04 + Apache + MariaDB + PHP + osTicket
   '- client-ubuntu    Ubuntu Server 24.04, the "employee computer" with the faults
```

Both VMs use a bridged network adapter on the same Wi-Fi network.

## Tools and skills

osTicket, Ubuntu Server, Apache, MariaDB, PHP, VirtualBox, SSH, Windows PowerShell, Linux command line (`ip`, `ping`, `resolvectl`, `top`, `df`, `du`, `passwd`, `chage`, `apt`, `nc`), SLA and priority handling, ticket escalation, technical documentation.

## Tickets

| # | Ticket | Category | Priority | Root cause |
|---|---|---|---|---|
| 1 | [Password reset](tickets/ticket-01-password-reset.md) | Password Reset | Normal | Forgotten password |
| 2 | [No internet](tickets/ticket-02-no-internet.md) | No Internet | High | Missing default route |
| 3 | [Slow computer](tickets/ticket-03-slow-computer.md) | Slow Computer | Normal | Runaway processes using the CPU |
| 4 | [Printer issue](tickets/ticket-04-printer-issue.md) | Printer Issue | Normal | Print Spooler service stopped |
| 5 | [Internet not working properly](tickets/ticket-05-ipv6-dns.md) | No Internet | High | Network does not carry IPv6 |
| 6 | [Cannot install software](tickets/ticket-06-software-install.md) | Software Install | Low | User has no admin (sudo) rights |
| 7 | [Account locked](tickets/ticket-07-account-lock.md) | Account lock | Emergency | Account password locked |
| 8 | [Email client cannot connect](tickets/ticket-08-email-client.md) | Email Issue | Low | Wrong mail server port (143) |
| 9 | [Disk almost full](tickets/ticket-09-disk-full.md) | Disk/Boot Issue | Emergency | Large file filling the disk |

See the [summary report](report/summary.md) for counts by department and priority, SLA results and recommendations.

## Repository structure

```
home-lab-helpdesk/
  README.md
  tickets/       one write-up per ticket
  report/        summary report
  screenshots/   screenshots used by the write-ups
```

## Notes

- All problems were created on purpose in a lab, so the ticket times are lab times.
- Passwords are not included, and screenshots were checked so that personal email addresses are hidden.
- Internal IP addresses (10.x.x.x) are private lab addresses.
