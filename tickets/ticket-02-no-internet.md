# Ticket 02: No Internet

- **Ticket ID:** #567794
- **Title:** No internet connection on my computer
- **Reporter / Department:** Kamala Silva / Network
- **Category / Priority / SLA:** No Internet / High / High (8 hours)
- **Opened / Closed:** 12/9/26 4:50 PM / 12/10/26 3:42 PM
- **Time to resolve:** Closed 8 minutes before the SLA due date (12/10/26 3:50 PM), within SLA
- **Assigned to:** Tier2 Agent

## User reported
"I cannot open any website and I cannot reach any online service. This started this morning. Please help urgently."

## Steps taken
1. Reproduced on `client-ubuntu`: `ping 8.8.8.8` worked, then `sudo ip route del default`, then `ping 8.8.8.8` returned "Network is unreachable".
2. Ticket created from the customer portal and routed to Network with High priority and High SLA by the No Internet help topic.
3. Assigned to Tier2 Agent and posted an internal note with the connectivity check plan.
4. `ip a`: interface `enp0s3` is UP with IP 10.152.141.209/24, so the network card and IP are fine.
5. `ip route`: only the local network and gateway entries, no `default via ...` route. `ip route show table all | grep default` returned nothing.
6. `ping -c 3 10.152.141.111` (gateway): 0% packet loss, so the gateway is reachable.
7. `sudo netplan apply`, then `ip route` showed `default via 10.152.141.111 dev enp0s3 proto dhcp` again.
8. `ping 8.8.8.8` and `ping google.com`: both 0% packet loss.

## Root cause
The default route was missing from the routing table (removed in this lab with `ip route del default`). The network card, IP address and gateway link were all fine, so the computer could reach the local network but had no path to the internet.

## Resolution
Ran `sudo netplan apply`, which re-applied the network settings and restored the default route from DHCP. Confirmed with `ip route`, `ping 8.8.8.8` and `ping google.com`. Replied to the user and closed the ticket within the SLA.

## Prevention / follow-up
- For "no internet" tickets, check in order: IP address (`ip a`), default route (`ip route`), gateway ping, 8.8.8.8 ping, then DNS (`ping google.com`).
- If an IP address and gateway ping work but nothing else does, look at the default route first.
- Document the expected gateway IP for each network so faults are found faster.
- If it keeps happening, check the DHCP lease and the network configuration for the cause.

## Screenshots
- ![reproduce](../screenshots/ticket-02-reproduce.png)
- ![created](../screenshots/ticket-02-created.png)
- ![diagnosis](../screenshots/ticket-02-diagnosis.png)
- ![fix](../screenshots/ticket-02-fix.png)
- ![closed](../screenshots/ticket-02-closed.png)
