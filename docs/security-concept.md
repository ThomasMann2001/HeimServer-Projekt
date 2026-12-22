# Security Concept

This document describes the security approach of my Unraid-based homelab.

The setup is not an enterprise environment, but I try to apply practical security principles where they make sense: keep services private by default, separate devices into different networks, use VPN for remote access and make backups part of the overall security concept.

---

## Security Approach

The main idea is simple: internal services should not be reachable from everywhere just because they are running.

The current approach is based on:

- VPN-first remote access
- internal services private by default
- UniFi-based network segmentation
- firewall rules between networks
- internal DNS through AdGuard Home and Unbound
- internal reverse proxying through Nginx Proxy Manager
- IDS/IPS on the UniFi gateway
- AppData, share-level and offsite backups
- careful handling of sensitive services like Vaultwarden

I try to keep the setup understandable. If I add an exception or allow traffic between networks, I want to know later why it exists.

---

## Current Security Measures

| Area | Status | Notes |
|---|---|---|
| VPN access | Implemented | Preferred method for remote access |
| Public exposure | Avoided by default | Internal services are not exposed directly unless there is a clear reason |
| Internal DNS | Implemented | AdGuard Home and Unbound are used for local name resolution and filtering |
| Reverse proxy | Implemented | Nginx Proxy Manager is used mainly for internal service access |
| VLAN segmentation | Implemented | Devices are separated by role and trust level |
| Firewall rules | Implemented | Traffic between networks is restricted |
| IDS/IPS | Enabled | Used on the UniFi gateway as an additional visibility layer |
| AppData backup | Implemented | Important for service recovery |
| Offsite backup | Implemented | Append-only, so it cannot be deleted from the server side |
| Offsite backup monitoring | Implemented | Alerts for failed or missing backup runs |
| Local backup monitoring | Planned | The weekly and monthly share backups are not monitored yet |
| Gateway access per network | Planned | Limit what less trusted networks can reach on the gateway itself |
| Access from the server network | Planned | Limit what the server network can reach in the other internal networks |

---

## Access Model

Remote access is handled through VPN. I prefer reaching services through a VPN tunnel instead of exposing them directly to the public internet.

| Source | Access idea |
|---|---|
| Management devices | Access to management interfaces and administrative services |
| Trusted clients | Access to internal services |
| VPN clients | Remote access to selected internal services |
| IoT devices | Limited access where smart home communication requires it |
| Guest devices | Internet-only access |
| Work devices | Internet-only access, isolated from all internal networks |
| Gaming devices | Internet-only access, isolated from all internal networks |
| Lab devices | Restricted testing access, separated from normal production services |
| Offsite backup target | Reachable only from the Unraid server for backups, cannot open connections into my internal networks |

The important part for me is that access paths are intentional. A service being available on the network should not automatically mean that every device can reach it.

---

## Network Segmentation

The network has been migrated from a mostly flat home network to a segmented UniFi setup.

Current networks:

| Network | Purpose |
|---|---|
| Default / Native | Compatibility and transition network |
| Management | Network and admin devices |
| Trusted | Main trusted clients and daily-use devices |
| Untrusted | Less trusted client devices with restricted internal access |
| Server | Unraid and infrastructure services |
| Media | Media and TV devices |
| IoT | Smart home and IoT devices |
| Guest | Guest devices in UniFi's Hotspot zone with internet-only access |
| Work | Work devices with their own company VPN |
| Gaming | Consoles and gaming PCs with unfiltered DNS |
| Lab | Testing and lab devices |
| Print | Printer devices |
| VPN | Remote access to selected internal services and the offsite backup tunnel |

Most of these networks are in UniFi's Internal zone, where block rules separate the less trusted networks from the rest. Only Guest and VPN are in other zones.

The segmentation is not meant to make the network complicated for no reason. It helps me separate devices that should not fully trust each other.

More details: [Network Segmentation](network-roadmap.md)

---

## Firewall Approach

The firewall uses UniFi's zone-based firewall model. The rules follow one basic rule: allow what is needed and block unnecessary lateral movement.

Current direction:

- management devices can access required management interfaces
- trusted clients can access internal services
- VPN clients can access selected internal services
- server services are not reachable from every network by default
- IoT devices are limited to required smart home communication
- guest devices are in UniFi's Hotspot zone and only get internet access
- work devices only get internet access and cannot reach internal networks
- gaming devices only get internet access and cannot reach internal networks
- printer access is limited to printing-related traffic
- lab devices are separated from normal productive services where possible
- untrusted devices are not treated like trusted clients
- the offsite backup target can only be reached by the Unraid server and cannot start connections into my internal networks

I try not to create random allow rules just to make something work quickly. If an exception is needed, it should be documented or cleaned up later.

What is still missing is a restriction for the server network. There is no block rule for it yet, so it can open connections into all other internal networks. Home Assistant needs this for IoT and media devices, but not for the rest. A compromised container would therefore have more access than it needs. I want to limit this to the networks that are really required.

---

## Gateway Security and IDS/IPS

The UniFi gateway is used for routing, firewall rules, IDS/IPS and network management.

IDS/IPS is enabled as an additional visibility layer. I do not treat it as a replacement for segmentation, updates, backups or careful service exposure.

I mainly use it for:

- spotting suspicious traffic
- getting more visibility into network activity
- reviewing alerts when something looks unusual
- learning how normal traffic in my network behaves

One open point is the gateway itself. By default, UniFi lets the whole Internal zone reach the gateway on all of its services, including the management interface. Segmentation protects the other networks, but not the gateway. For IoT, Lab, Gaming and Work I want to allow only what these devices actually need from the gateway, like DNS and DHCP, and block the rest.

For a homelab, I think the realistic goal is not to pretend that this is a full security operations setup. The useful part is building habits around visibility, review and clean network design.

---

## Internal DNS and Reverse Proxy

AdGuard Home and Unbound are used for internal DNS and filtering.

This makes service access cleaner because I do not have to rely on remembering IP addresses and port numbers for every service. It also gives me visibility into DNS requests and one central place for DNS-related changes.

Not every network uses AdGuard. The work and gaming networks use the UniFi gateway as DNS server with Quad9 as upstream. Some things in games did not work reliably behind my DNS filtering, so gaming devices get unfiltered DNS. Work devices are kept completely separate from my internal services, including DNS.

Nginx Proxy Manager is used as the internal reverse proxy. It provides cleaner access to selected services and handles internal HTTPS access paths.

For internal HTTPS I use a Let's Encrypt wildcard certificate. It is issued through a DNS challenge, so no port has to be opened and the server does not have to be reachable from the internet. With a wildcard certificate, the names of my individual services also do not show up in the public certificate logs.

CrowdSec is used around the proxy stack as an additional security and visibility component. It is not a replacement for firewall rules or VPN-first access, but it adds another layer to the setup.

---

## VPN-First Remote Access

VPN is the preferred way to access internal services remotely.

This keeps the attack surface smaller and makes the setup easier to reason about. Instead of exposing many individual services, remote clients first connect through VPN and then access only the internal services they are allowed to use.

Current approach:

- internal services stay private by default
- remote access goes through VPN
- public exposure is avoided unless there is a clear reason
- firewall rules define what VPN clients can reach

The offsite backup target also connects through WireGuard on the gateway, but in its own VPN network, separate from my remote devices. Firewall rules only allow the Unraid server to reach it.

---

## Container and Service Handling

Most services run as Docker containers on Unraid.

I use containers mainly for maintainability and separation. I do not treat containers as a perfect security boundary, but they help keep services organized and easier to back up or restore.

Current principles:

- persistent data is stored outside the container itself
- AppData is separated from container images
- only required ports should be exposed internally
- important containers need backup and restore planning
- test services should be separated from important services where possible

---

## Backup and Recovery

Backups are part of the security concept.

They help with problems that parity cannot solve, for example accidental deletion, broken updates, misconfiguration, corruption or ransomware.

Current backup-related measures:

- AppData backup for service recovery
- weekly backup for photos and selected important data
- monthly backup for mostly static archive data
- dedicated local backup disk
- backup data separated from normal productive storage
- offsite backup for important data
- monitoring and notifications for the offsite backup job

The offsite backup runs in append-only mode. The Unraid server can add new snapshots, but it cannot delete existing ones. For me, this is the part that matters most against ransomware: even if the server itself were compromised, the offsite copies would stay intact.

Unraid parity is active and protects against a single data disk failure. It is still not a backup.

I have tested restoring files from the offsite backup. Restore tests for AppData and the local share backups are still open.

More details: [Backup Strategy](backup-strategy.md)

---

## Sensitive Services

Some services need extra care because they contain sensitive data or control important parts of the environment.

| Service | Why it matters |
|---|---|
| Vaultwarden | Contains password manager data |
| Home Assistant | Controls smart home devices and automations |
| Immich | Stores personal photos |
| Nginx Proxy Manager | Central internal access point for selected services |
| AdGuard Home / Unbound | Important for internal DNS and filtering |
| UniFi Gateway | Central routing, firewall, IDS/IPS and network control component |
| Backup target | Should not be treated like normal shared storage |
| Offsite backup target | Holds copies of important data outside my home and is only reachable through the tunnel |

For these services, access control and backups are more important than for temporary or experimental containers.

---

## Monitoring and Visibility

Visibility is still an area I want to improve, but there are already a few useful sources.

Current visibility sources:

- UniFi gateway statistics and security events
- IDS/IPS findings on the gateway
- DNS query visibility through AdGuard Home
- device visibility through UniFi and network tools
- Uptime Kuma push monitoring for the offsite backup job, with alerts to my phone through Home Assistant
- Unraid notifications from the offsite backup script as a second alert path
- service logs where needed

Alerting for the offsite backup is in place now. The next steps are monitoring for the weekly and monthly share backups and better alerting for network and security events that are worth reviewing.

---

## Open Points

Things I still want to improve:

- test and document restores for AppData and the local share backups
- add monitoring for the weekly and monthly share backups
- restrict gateway access for less trusted networks
- restrict what the server network can reach in the other internal networks
- improve monitoring and alerting for network and security events
- review firewall exceptions over time
- review IDS/IPS findings and tune the setup if needed
- keep DNS, reverse proxy and firewall documentation aligned
- add more sanitized screenshots and example configurations
