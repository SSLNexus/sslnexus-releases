# SSLNexus Client Server 2.1.0 revision 1

Released 1 January 2027

## Before upgrading

Plan a maintenance window and keep a verified off-host backup, the previous release and any separate backup decryption identity. PostgreSQL creates four new indexes for certificates, jobs and schedules. Allow extra time and disk space. Writes may wait while the indexes are created.

- **Standalone packages.** From 2.0.0 revision 2, use **Prepare upgrade** in **Operations & health** when the release is offered. Standalone installations on 2.0.0 revision 1 should follow the [revision 2 upgrade guide](https://sslnexus.com/docs/upgrades/#r1-to-r2) first.
- **Active-active packages.** Start on **Controller A**, even when B is the database writer. Use the HA upgrade action or the installer kit matching A. The witness remains a voter.
- **Active-standby packages.** Start on **active Controller A** with a healthy, synchronised standby and a working recovery console. If B is active, complete a planned return to A and wait for a new checkpoint. Follow the installer instructions on A, then B, then A again.
- **Source installations.** Follow the source upgrade instructions in the new source archive.

Controllers can use different supported Linux distributions. For a package installation, A coordinates delivery to B. Do not upgrade B independently. Complete the upgrade on both controllers before adding a cloud connection.

## Certificates for databases and other services

Under **Deployment Targets**, select the operating system first, then the application. A database host can receive certificates without running a web server. Choose Linux over SSH or Windows over WinRM to see the corresponding Microsoft SQL Server option.

| Application | What to check before deploying |
| --- | --- |
| MySQL and MariaDB | Identify the active configuration and TLS listener. Linux rotation uses a local administrative connection. Windows requires a service restart. |
| PostgreSQL | Configure TLS on the instance first. SSLNexus rotates the existing PEM certificate and key. Choose the correct cluster or Windows service. |
| Microsoft SQL Server | Confirm the instance, TCP port and listener mode. Linux uses PEM files. Windows uses a machine certificate. Schedule a restart. |
| HAProxy and Grafana | Select the existing certificate files and listener. HAProxy uses a combined PEM file. Grafana requires restart approval. |
| Postfix and Dovecot | Check the mail protocol, port and TLS mode. Coordinate changes when both services use the same certificate. |
| Remote Desktop and Remote Desktop Gateway | Confirm the existing binding. Keep an independent route to administer the host during a restart. |
| Proxmox VE and VMware ESXi | Select the Proxmox node proxy certificate or a standalone ESXi host. Use the vCenter workflow for the vCenter Machine SSL certificate. |

For a first TLS installation on Linux MySQL, MariaDB or SQL Server, explicitly approve initialisation and the restart. For an existing installation, select the active paths and leave initialisation off. Check the certificate on a fresh connection to the intended service after deployment.

The new adaptors are available with Enterprise or a valid individual entitlement for the application and platform. Individual access ends at the signed expiry time. A successful licence refresh applies paid renewals. Other valid entitlements remain independent.

Network targets can check a service address and port separately from the management connection. Management tests detect login pages and failed authentication. Kemp LoadMaster can optionally bind a certificate to a selected SSL virtual service.

## Cloud certificates

Compare inventories, identify expiring certificates and review changes to associated resources. Run a scan manually or schedule read-only scans every 6, 12 or 24 hours. If a scan fails, the previous complete inventory remains available.

- **AWS Certificate Manager.** Administrators with unmetered internal PKI access can request renewal of eligible exported AWS private certificates with appropriate AWS permissions. Each request requires confirmation. Check the next scan for the result before repeating a request.
- **Azure Key Vault.** Review the latest public certificate version in a vault on public Azure. Each connection covers one tenant and one vault.
- **Google Cloud Certificate Manager.** Review a project and location. A pasted token supports manual scans. Scheduled scans need an externally refreshed token file on the controller.

Azure and Google connections are read-only. Optional alerts summarise expiry, changes and scan failures. Review any unconfirmed delivery before sending another notification.

## Deep Discovery

Compare the certificates presented by TLS services or held in Kubernetes ConfigMaps and Java stores. Group matches by fingerprint and inspect each binding for gaps, replacements or chain changes. The previous complete inventory remains available during an interrupted import.

Manual review is the default. Organisation administrators can authorise an exporter to refresh an approved set of bindings, rotate its token and enable change alerts. Local collection can run every 6, 12 or 24 hours.

The standard HTTPS configuration accepts inventory uploads up to 32 MiB and collector registrations up to 5 MiB. Existing customised sites retain their settings. Review request limits on any separate reverse proxy.

## Automation, reporting and recovery

- Certificate job approvals and queue changes wake the scheduler. Existing ownership, policy and maintenance checks still apply. Delivery receipts help administrators identify notifications that require review.
- Certificate lists and reports read less data from PostgreSQL. Large inventories can be browsed one page at a time.
- Audit forwarding can recover unsent events after an outage or restart. This option is off by default. Events with an uncertain delivery outcome require manual review.
- Source installations keep their Ansible runtime separate from the runtime installed by DEB and RPM packages.

After restoring a backup, check credentials, installation keys and notification destinations. Restore externally managed Google token files separately. Reconcile outstanding renewals and notifications before resubmitting them. Retain local audit files while pending events refer to them.
