# Getting Started Guide – changelog

## 1.3 – December 2026
- Section 8.3: corrected "Use Private IP" (how RMM reaches the new VM) and "Private IP" (fixed IP for the new VM), now separate rows.
- Section 8.6: how the target's IP address is chosen, and a note on keeping the same IP addresses (needs a RackWare bridge server or 1:1 NAT – plan it with RackWare).
- Section 6.1: OCI policy statements split into two blocks with no comment line inside, so they paste cleanly into the OCI policy editor.
- The commands file is now attached to each release as getting-started-commands.txt, and the guide uses that name.
- Code blocks labelled with the right language (OCI rule and policy text, PowerShell for Windows).

## 1.2 – November 2026
Second validation by an independent "new customer" walk-through (0 blockers, 4 major findings).
- OCI permissions moved before the Cloud User form, with the complete minimum policy, dynamic group (instance principal) and API-key options.
- BYOL trial clarified: 2 free licenses valid 30 days, requested with `rwadm relicense` + email.
- Pre-Provisioning wording corrected (target VM is created when the wave starts).
- New section 9.8 "Stop protecting a server / clean up".
- Firewall how-tos (OCI Security List, firewalld), DR dialog options, schedule ranges, toolbar tooltip names, sizing aligned with the Marketplace listing.
- Plain-text commands file for copy and paste.
- Moved from Word to Markdown in this repository.

## 1.1 – November 2026
First validation walk-through (1 blocker, 36 findings).
- Web-console user creation for all Marketplace listings; DR disk (ZFS pool) setup; licensing steps.
- Existing-target registration, failover groups with tiers, labelled icon toolbars.
- Clarified the two meanings of Complete Failover; cutover guidance; consistent example names; personal names removed from screenshots.

## 1.0 – November 2026
First version, built from a live migration and DR test on RMM 7.7.6.5 in OCI.
