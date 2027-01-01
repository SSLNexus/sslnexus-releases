# SSLNexus Client Server 2.1.0 revision 1

1 January 2027

- **Deployment targets.** Manage TLS certificates on standalone MySQL, MariaDB, PostgreSQL and Microsoft SQL Server hosts running Linux or Windows. Added HAProxy, Grafana, Postfix, Dovecot, Remote Desktop, Remote Desktop Gateway, Proxmox VE and standalone VMware ESXi.
- **Licensing.** The new adaptors are available with Enterprise or an individual application and platform entitlement. Individual access expires at the signed end of term. A successful licence refresh applies paid renewals.
- **Network services.** Check the live certificate on a different address from the management connection. Kemp LoadMaster can optionally bind the certificate to an SSL virtual service.
- **Certificate jobs.** New jobs and approvals wake the scheduler. Job outcomes, audit records and notification receipts are saved together.
- **Cloud certificates.** Compare inventories from AWS Certificate Manager, Azure Key Vault and Google Cloud Certificate Manager. Request renewal for eligible exported AWS private certificates with the required access. Azure and Google connections are read-only.
- **Deep Discovery.** Compare public certificates from TLS services, Kubernetes ConfigMaps and Java stores against an approved list. Review coverage gaps, certificate replacements and chain changes.
- **Audit forwarding.** Enable optional recovery of unsent events after a restart or outage. Review events with an uncertain delivery outcome before retrying.
- **Performance.** Certificate pages and reports retrieve less data. Schedule time and disk space for PostgreSQL to create four new indexes during the first upgrade.
- **High availability.** For native packages, begin on Controller A. Active-standby requires A to be active with a healthy, synchronised standby. Use the coordinated installer and keep the roles unchanged.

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

# SSLNexus Client Server 2.0.0 revision 1

- Updated the HTTP server to fix a crash affecting HTTP/1 connections (GO-2026-6859).
- Automate certificate issuance, renewal, replacement, deployment and supported revocations through Management API v1 on every licence tier. Limit each access key by estate, target, permission and expiry.
- Issue and renew Let’s Encrypt certificates, including wildcards, with DNS-01. Connect Cloudflare, Amazon Route 53, OVHcloud, PowerDNS Authoritative, ClouDNS or Infoblox NIOS. Indusface zones can delegate validation by CNAME to a connected zone.
- Choose when a certificate renews using either the percentage of its lifetime remaining or a fixed number of days before expiry.
- See which renewal policies may be affected by shorter public certificate lifetimes and how much time each policy allows for recovery.
- Deploy certificates to PRTG on Windows and use a signed licence file for eligible offline Enterprise installations.

# SSLNexus Client Server 1.0.12

16 October 2026

- Update certificate-chain verification to reject compromised intermediate certificates (GO-2026-6809).

- Schedule optional security-only or full host updates on every plan.
- Review, edit, download or restore the maintenance playbook.
- Receive advance notices and a report after patching, reboot and recovery checks.
- Verify a remote backup before patching, using saved target access or a dedicated backup server.
- Send overdue-recovery alerts to registered Client Area members and manage outdated member access.
- Encrypt new recovery archives with an optional separately held recovery key.
- Give new Linux deployment targets individual SSH keys, with verified replacement and preserved backup, restore and migration mappings.
- Expand or collapse individual maintenance attempts to review their details.

- Open relevant documentation directly from administration pages, sections and certificate-provider selection.
- Reverse optional keystore encryption with a supported offline command, with verification and resumable conversion.
- Report missing GoDaddy and The SSL Store certificate statuses explicitly.
- Distinguish observed post-quantum certificate algorithms from hybrid TLS key exchange in SSL Monitoring.
- Use reporting hostnames separately from target connection addresses.
- View support conversations with formatting, supported attachments and reviewed diagnostic reports.
- Show customer-facing staff public usernames and detailed support usage history.
- Receive eligible evaluation extensions through the existing licence refresh.

See `RELEASE_NOTES_1.0.12.md` for upgrade requirements and feature details.

# SSLNexus Client Server 1.0.11

12 October 2026

- Reissue retained, valid certificates without contacting the certificate authority or consuming issuance limits or charges. Existing keys, serial numbers and expiry dates are preserved. Request new certificate remains a separate action.
- Keep a versioned certificate store for recovery and redeployment. Optional local keystore encryption includes automatic unlock and migration for existing material.
- Preserve the selected nginx or Apache engine and shared-site configuration. Validate configuration before reload; Reissue does not install or start another web server.
- Improve retained-key reuse for Tomcat, PaperCut and Launchpad, and preserve the recorded PaperCut keystore location across year changes.
- Select the intended IIS site and preserve supported existing bindings without a host-wide IIS reset.
- Group discovery observations by certificate fingerprint and exclude loopback-only names and unrelated default certificates. Remove unwanted inventory entries while retaining deployed files and issuance history.
- Strengthen session invalidation, password-change enforcement, multi-factor attempt limits, diagnostic redaction and encrypted audit forwarding.
- Use a short-lived account handoff code without transferring the local password verifier.

Back up configuration, database, certificate artifacts and protected unlock material before upgrading. Existing plaintext material remains unchanged until optional encryption is enabled or migrated. Protect the unlock key and backups together; automatic local unlock does not protect a host under an attacker's full control. Audit collectors using HTTP must be reconfigured for HTTPS or TLS syslog.
