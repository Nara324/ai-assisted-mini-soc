# Day 2: Sending Windows logs to Wazuh

## Lab setup
| Machine | Role |
|---|---|
| Wazuh 5.0.0 VM (4 CPU, 8 GB RAM) | SIEM: manager, indexer, dashboard |
| Windows 11 VM (2 CPU, 6 GB RAM) | Monitored endpoint with Wazuh agent |

Data flow: Windows event -> agent -> manager -> indexer -> dashboard

## Test
I made 3 failed logons with a user that does not exist and
searched for them in Threat Hunting > Findings:

    event.action: "authentication-failure"

Wazuh showed all 3 as "Logon failed - testuser" with level low.

![Failed logons in Wazuh](day-02-findings.png)

## Problems I solved
- Copy and paste did not work in the Windows VM. I fixed it with VirtualBox Guest Additions.
- VirtualBox warned about the graphics controller. I changed it to VMSVGA.

## What I learned
On day 1 I had to search for the log by hand on one computer. A SIEM collects logs from all computers in one place, so an analyst can search them together and notice an attack faster.

## Sources
- https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html
- https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html
