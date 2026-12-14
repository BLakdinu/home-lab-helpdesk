# Ticket 03: Slow Computer

- **Ticket ID:** #317468
- **Title:** My computer is very slow
- **Reporter / Department:** Sunil Fernando / Hardware Support
- **Category / Priority / SLA:** Slow Computer / Normal / Normal (24 hours)
- **Opened / Closed:** 12/10/26 8:56 PM / 12/10/26 11:14 PM
- **Time to resolve:** 2 hours 18 minutes (within SLA)
- **Assigned to:** Tier1 Agent

## User reported
"My computer has become very slow and takes a long time to respond. It started a few hours ago."

## Steps taken
1. `uptime`: load average high (1.27-1.80) on a 1-CPU VM. Normal was 0.13.
2. `top`: two `yes` processes using ~50% CPU each.
3. `ps aux --sort=-%cpu | head -5`: confirmed PIDs 1028 and 1029 at 49.1% CPU each.
4. `free -h`: 628Mi of 961Mi RAM available, no memory pressure.
5. `df -h`: root disk 59% used, 3.2G free, no disk pressure.
6. `pkill yes`, then `pgrep yes` returned exit code 1 (no processes left).
7. `uptime`: load average dropped to 0.17.

## Root cause
Two runaway background processes consumed almost all CPU. Not a memory, disk or hardware fault.

## Resolution
Stopped both processes with `pkill yes`. Load returned from 1.80 to 0.17 and CPU idle rose to 89.6%. Replied to the user and closed the ticket.

## Prevention / follow-up
- Monitor CPU and load regularly.
- Check unknown processes with `top` or `ps` before they cause slowdowns.
- If load stays high with no runaway process, consider adding CPU or RAM.
- Ask users to restart the computer and reopen the ticket if it recurs.

## Screenshots
- ![reproduce](../screenshots/ticket-03-reproduce.png)
- ![created](../screenshots/ticket-03-created.png)
- ![diagnose](../screenshots/ticket-03-diagnose.png)
- ![note](../screenshots/ticket-03-note.png)
- ![resolve](../screenshots/ticket-03-resolve.png)
- ![resolve-top](../screenshots/ticket-03-resolve-top.png)
- ![closed](../screenshots/ticket-03-closed.png)