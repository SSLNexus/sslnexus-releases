# SSLNexus Client Server 2.0.0 revision 2

19 December 2026

Manage a pair of controllers, plan operating system updates and check backup access from the same console. Standalone installations retain their local schedules and firewall settings.

**Upgrading from 2.0.0 r1?** Back up the installation and use the signed DEB or RPM. The r1 dashboard can announce r2 but cannot retrieve it from its separate release tag. [Follow the native upgrade guide](https://sslnexus.com/docs/upgrades/#r1-to-r2).

## Changes in r2

- **Controller HA.** Run two active controllers with a third voting host. Review PostgreSQL replication and quorum, request a planned writer switch and inspect HA actions in Operational Audit.
- **Active-standby recovery.** Use a second controller as a streaming standby. Review replication and file synchronisation before an administrator-led switchover. Settings shows the selected mode once enrolment begins.
- **System maintenance.** Review the schedule, backup destination, playbook and alerts together. Verify backup access before an update. On an active pair, follow each controller’s progress and see the partner’s pending window and outstanding tasks.
- **Firewall and email.** Verify network access between enrolled members over IPv4 or IPv6. Review changes before applying them to a partner. Administrators can approve sharing mail settings and use the partner for maintenance alerts when the local SMTP route is unavailable.
- **Licensing and recovery.** Submit a recovery request from a reinstalled controller. A signed Enterprise installation can check in while retaining its local licence and Client Area connection.
- **Administration.** Updated Overview, Settings, Internal ACME CA, MSP Clients, Deployment Targets and audit views bring status and actions together. The dashboard and `ssl-nexus --version` show the package revision.
- **Installation.** Linux packages provide a pinned Ansible runtime. Upgrades verify the running revision and check PostgreSQL readiness. Existing administrators return to sign-in after an upgrade.

**Customer Relay 1.0.2** is available as a separate [Linux or Windows installation](https://sslnexus.com/releases/relay-1.0.2/). It adds Microsoft AD CS over CES HTTPS, Google Trust Services ACME and an updated management console. Upgrading the Client Server leaves customer Relay installations unchanged.

## Choosing a controller configuration

**Settings → Controller HA** provides active-active operation with two controllers and a witness. Both application endpoints can serve requests. PostgreSQL has one writer at a time. The witness holds a vote and stores no certificate data. To reach the other controller during an outage, use its hostname or a redundant traffic entry point.

**Settings → High Availability** provides active-standby recovery. Check replication, confirm that the former active controller is isolated and follow the recovery procedure before promoting a standby after a failure. Keep independent backups with either configuration.

## Before you update

Use the [release packages and verification files](https://github.com/SSLNexus/sslnexus-releases/releases/tag/v2.0.0-r2). Preserve the previous installer, a tested off-host backup and any separate recovery identity. After the upgrade, confirm 2.0.0 r2, sign in with an existing account and verify the certificate inventory and backup settings. If an approved offline Enterprise licence checks in, a signed revocation still takes effect.

# SSLNexus Client Server 2.0.0 revision 1

Updated the HTTP server to fix a crash affecting HTTP/1 connections (GO-2026-6859).

## Automate certificate management

Open **API Access** in the Control Centre to create an expiring key for an estate. Choose which targets and operations the key can access. Management API v1 is available on every licence tier and uses the same certificate authorities, deployment targets and permissions as the Control Centre. Use it to list certificates, request issuance or renewal, approve a renewal, deploy a certificate and follow the resulting job. The installed API guide, OpenAPI specification and curl, PowerShell and Ansible examples are in `/usr/share/doc/ssl-nexus/`.

## Issue and renew with DNS-01

Under **Organisations**, select **Configure DNS-01** beside a verified parent domain. Connect Cloudflare, Amazon Route 53, OVHcloud, PowerDNS Authoritative, ClouDNS or Infoblox NIOS. For an Indusface zone, delegate its challenge name by CNAME to a connected zone.

For a public certificate, select **Let’s Encrypt → ACME directory → Production** on the deployment target and choose **DNS-01** on the certificate. SSLNexus publishes the challenge TXT value, waits for authoritative DNS, and removes its value after validation. The same connection supports renewals and wildcard certificates. To replace an existing diagnostic certificate, save the Production directory on its target and choose **Request new certificate**.

## Plan renewals as certificate lifetimes change

In **Certificates → Renewal policy**, choose a fixed number of days or a percentage of the certificate’s lifetime remaining. Percentage-based policies adapt to the lifetime of each newly issued certificate. **Overview → Certificate validity notices** shows announced lifetime changes, affected policies and the projected time available to recover if renewal fails.

## Windows deployment and offline Enterprise licensing

SSLNexus supports certificate deployment to PRTG on Windows. Offline Enterprise licensing is available by quote. Administrators can upload a signed licence file, receive reminders from 30 days before expiry and retain management through seven days of grace. Installed certificates remain in place after licence expiry. For active-standby recovery, isolate the former active server before promoting its standby. See `OFFLINE-ENTERPRISE.md` in the installed documentation for configuration and recovery.
