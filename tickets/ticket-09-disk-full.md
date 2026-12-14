# Ticket 09: Disk Almost Full

- **Ticket ID:** #413771
- **Title:** Computer disk is almost full
- **Reporter / Department:** Sunil Fernando / Hardware Support
- **Category / Priority / SLA:** Disk/Boot Issue / Emergency / Critical (4 hours)
- **Opened / Closed:** 12/12/26 2:26 PM / 12/12/26 2:38 PM
- **Time to resolve:** 12 minutes (within SLA, due 12/14/26 12:00 PM)
- **Assigned to:** Tier1 Agent

## User reported
"My computer is running out of disk space and shows warnings. I cannot save new files and everything is getting slow. Please help."

## Steps taken
1. Reproduced on `client-ubuntu`: `df -h /` showed 59% used (3.2G available). `sudo fallocate -l 2G /var/tmp/bigfile.img` created a large file and `df -h /` then showed 85% used (1.2G available).
2. Ticket created from the customer portal and routed to Hardware Support with Emergency priority and Critical SLA by the Disk/Boot Issue help topic.
3. Assigned to Tier1 Agent and posted an internal note with the disk space check plan.
4. `df -h /`: 85% used, 1.2G available.
5. `sudo du -ah / 2>/dev/null | sort -rh | head -15`: the largest single file is `/var/tmp/bigfile.img` (2.1G). The other large entries (`/usr`, `/swap.img`, `/var/lib/apt/lists`) are normal system files and were left alone.
6. Fix: `sudo rm /var/tmp/bigfile.img`, `sudo apt clean` and `sudo journalctl --vacuum-size=200M` (the logs were already small and freed 0B).
7. `df -h /`: 58% used, 3.3G available.
8. Replied to the user and closed the ticket.

## Root cause
A single 2.1G file in `/var/tmp` (created in this lab with `fallocate`) used most of the free space on the system disk. It was not a disk hardware fault or a log growth problem.

## Resolution
Removed the large file, cleaned the package cache and limited the journal size. Disk usage dropped from 85% to 58% (3.3G free). Replied to the user and closed the ticket within the SLA.

## Prevention / follow-up
- Monitor disk usage and send an alert when it passes about 80%.
- Find the cause with `df -h` and `du` before deleting anything, and never remove system files.
- Clean `/var/tmp`, the package cache (`apt clean`) and old logs regularly.
- Keep log rotation and a journal size limit in place so logs cannot fill the disk.
- Ask users not to store very large temporary files on the system disk.

## Screenshots
- ![reproduce](../screenshots/ticket-09-reproduce.png)
- ![created](../screenshots/ticket-09-created.png)
- ![note](../screenshots/ticket-09-note.png)
- ![diagnose](../screenshots/ticket-09-diagnose.png)
- ![resolve](../screenshots/ticket-09-resolve.png)
- ![closed](../screenshots/ticket-09-closed.png)
