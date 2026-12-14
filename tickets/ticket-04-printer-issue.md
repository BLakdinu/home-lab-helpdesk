# Ticket 04: Printer Issue

- **Ticket ID:** #289831
- **Title:** Cannot print documents
- **Reporter / Department:** Nimal Perera / Hardware Support
- **Category / Priority / SLA:** Printer Issue / Normal / Normal (24 hours)
- **Opened / Closed:** 12/11/26 10:34 AM / 12/11/26 10:45 AM
- **Time to resolve:** 11 minutes (within SLA, due 12/15/26 4:34 PM)
- **Assigned to:** Tier1 Agent

## User reported
"I cannot print anything from my computer. The print job does not start and nothing comes out of the printer."

## Steps taken
1. Reproduced on the Windows computer in an administrator PowerShell: `Get-Service Spooler` showed Running, `Stop-Service Spooler`, then `Get-Service Spooler` showed Stopped.
2. Ticket created from the customer portal and routed to Hardware Support with Normal priority and Normal SLA by the Printer Issue help topic.
3. Assigned to Tier1 Agent and posted an internal note with the print spooler check plan.
4. `Get-Service Spooler`: Status is Stopped, so the Print Spooler service was not running.
5. `Start-Service Spooler`: started the service again.
6. `Set-Service Spooler -StartupType Automatic`: makes the service start automatically after a restart.
7. `Get-Service Spooler`: Status is Running.
8. Replied to the user and closed the ticket.

## Root cause
The Print Spooler service was stopped (stopped in this lab with `Stop-Service Spooler`). Without it, print jobs cannot be queued or sent to the printer. Not a printer hardware fault.

## Resolution
Started the Print Spooler service with `Start-Service Spooler` and set its startup type to Automatic with `Set-Service`. Confirmed the service is Running with `Get-Service Spooler`. Replied to the user and closed the ticket within the SLA.

## Prevention / follow-up
- Check the Print Spooler service first for "cannot print" tickets, before looking at the printer or drivers.
- Set the service startup type to Automatic so it recovers after a restart.
- If the service stops again or print jobs stay stuck, stop the service, delete the files in `C:\Windows\System32\spool\PRINTERS`, then start the service again.
- Ask the user to try printing again and reopen the ticket if the problem comes back.

## Screenshots
- ![reproduce](../screenshots/ticket-04-reproduce.png)
- ![created](../screenshots/ticket-04-created.png)
- ![diagnose](../screenshots/ticket-04-diagnose.png)
- ![note](../screenshots/ticket-04-note.png)
- ![resolve](../screenshots/ticket-04-resolve.png)
- ![closed](../screenshots/ticket-04-closed.png)
