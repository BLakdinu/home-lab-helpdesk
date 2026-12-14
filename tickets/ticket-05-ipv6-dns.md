# Ticket 05: Internet Not Working Properly (IPv6 / DNS)

- **Ticket ID:** #386334
- **Title:** Internet is not working properly on my computer
- **Reporter / Department:** Sunil Fernando / Network
- **Category / Priority / SLA:** No Internet / High / High (8 hours)
- **Opened / Closed:** 12/11/26 2:30 PM / 12/11/26 2:44 PM
- **Time to resolve:** 14 minutes (within SLA, due 12/14/26 1:30 PM)
- **Assigned to:** Tier2 Agent

## User reported
"Some websites and online services do not load on my computer, although the network cable and connection look fine. Please help."

## Steps taken
1. Reproduced on `client-ubuntu`: `ping -c 3 google.com` tried the IPv6 address (2404:6800:4000:1006::65) and got 100% packet loss, while `ping -4 -c 3 google.com` reached the IPv4 address with 0% packet loss.
2. Ticket created from the customer portal and routed to Network with High priority and High SLA by the No Internet help topic.
3. Assigned to Tier2 Agent and posted an internal note with the IPv6 and DNS check plan.
4. Repeated both pings to confirm: IPv6 fails, IPv4 works.
5. `resolvectl status`: the DNS server is 10.152.141.111 on `enp0s3`, and `google.com` resolves correctly, so DNS is not the problem.
6. Checked APT: removed `/etc/apt/apt.conf.d/99force-ipv4` and ran `sudo apt update`, which still worked, so package updates on this VM are not affected.
7. Fix: `echo 'precedence ::ffff:0:0/96  100' | sudo tee -a /etc/gai.conf` so IPv4 addresses are preferred over IPv6.
8. `ping -c 3 google.com`: now uses the IPv4 address (142.250.134.113) with 0% packet loss.
9. Replied to the user and closed the ticket.

## Root cause
The network does not carry IPv6 traffic. The computer tries the IPv6 address first, so connections to sites that offer both IPv6 and IPv4 fail or stall. DNS, the network card and IPv4 connectivity are all fine.

## Resolution
Changed the address selection rules in `/etc/gai.conf` so IPv4 is preferred. `ping google.com` now works without needing `-4`. Replied to the user and closed the ticket within the SLA.

## Prevention / follow-up
- When a site fails but an IPv4 test works, compare `ping` with `ping -4` before looking at DNS or the cable.
- Ask the network team to fix the IPv6 route or turn off IPv6 on the router, which is the permanent fix.
- If `apt` ever fails on this kind of network, set `Acquire::ForceIPv4 "true";` in `/etc/apt/apt.conf.d/99force-ipv4`.
- Check `resolvectl status` to rule out DNS server problems.

## Screenshots
- ![reproduce](../screenshots/ticket-05-reproduce.png)
- ![created](../screenshots/ticket-05-created.png)
- ![note](../screenshots/ticket-05-note.png)
- ![diagnose](../screenshots/ticket-05-diagnose.png)
- ![resolve](../screenshots/ticket-05-resolve.png)
- ![closed](../screenshots/ticket-05-closed.png)
