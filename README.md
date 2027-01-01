# SSLNexus Client Server 2.1.0 revision 1

Released 1 January 2027

Manage certificates on standalone databases and other services, compare certificates across cloud accounts and discover where certificates are in use. Review the [release notes](https://github.com/SSLNexus/sslnexus-releases/releases/tag/v2.1.0) for changes and upgrade considerations.

## Choose your download

Download the [signed 2.1.0 release](https://github.com/SSLNexus/sslnexus-releases/releases/tag/v2.1.0) for the server where you will start the installation. Each installer kit includes its native package.

| Operating system | Installer kit | Native package |
| --- | --- | --- |
| Debian 12 or 13 and Ubuntu 22.04, 24.04 or 26.04, amd64 | `SSLNexus-Installer-1_amd64.tar.gz` | `ssl-nexus_2.1.0-1_amd64.deb` |
| RHEL, AlmaLinux, Rocky Linux, Oracle Linux or CentOS Stream 9 or 10, x86_64 | `SSLNexus-RPM-Installer-2.1.0-1.tar.gz` | `ssl-nexus-2.1.0-1.x86_64.rpm` |

Download the matching `.asc` signature for the file you chose. Verify the signature before extracting or installing it. Use a trusted copy of the SSLNexus release key. If this is your first installation, confirm the full fingerprint of `SSLNexus-Release-Signing.asc` through an independent SSLNexus contact before trusting the key.

`74BF4A349C301928FC648E143D8BF961F5457F79`

## New installations

Prepare a supported Linux server with a stable DNS hostname, a UTF-8 locale and access to its package repositories. Extract the verified installer kit into a new private directory. Run the following command from that directory.

```bash
sudo env LANG=C.UTF-8 LC_ALL=C.UTF-8 bash ./install.sh
```

Follow the prompts and protect the temporary setup link. Open it on a trusted management network, create the first administrator and activate the organisation's licence. If you are setting up high availability, start on Controller A and use the enrolment procedure for the other hosts.

## Upgrade an existing installation

Schedule a maintenance window. Complete any pending backup, restore or maintenance jobs. Keep a verified backup off the server, the previous release and any recovery identity needed to decrypt the backup. Allow extra disk space and time for PostgreSQL to create indexes.

| Installation | Where to start |
| --- | --- |
| Standalone, installed from a 2.0.0 revision 2 package | In **Operations & health**, select **Prepare upgrade** when 2.1.0 is offered. Review the version, then confirm **Back up and upgrade**. |
| Active-active, installed from a package | Start on **Controller A**, even if B is the database writer. Use **Prepare HA upgrade** when available or run the verified installer kit for A. Let A coordinate the update of B. |
| Active-standby, installed from a package | Start the verified installer kit on **active Controller A** after confirming replication and recovery readiness. Follow the instructions to update B, then run the same installer again on A. |
| Installed from source | Use the source upgrade guide supplied with the target source archive. Keep the existing installation method. |

The controllers may use different supported Linux distributions. Choose the kit for A. A delivers the files B needs through the HA procedure. Do not run a separate package transaction on B or install the Client Server on the witness.

For active-standby, if B is active, complete a planned return to A first. Wait for streaming replication, a fresh checkpoint and a working recovery console on B. Keep the roles unchanged throughout the upgrade.

For a standalone system still on **2.0.0 revision 1**, follow the [signed native upgrade instructions for revision 2](https://sslnexus.com/docs/upgrades/#r1-to-r2) first. For an earlier release or a pair with different installation histories, confirm the upgrade path with Support before proceeding.

## After upgrading

Check version **2.1.0 revision 1**, sign in with your existing account and confirm licences, deployment targets, certificates and backup settings. Check both controllers and replication on an HA installation. Take a new backup after the checks pass.

The installed guides are in `/usr/share/doc/ssl-nexus/`. See `INSTALLATION.md` for first access, `APPLICATION_UPGRADES.md` for coordinated upgrades and recovery, and `RELEASE_NOTES_2.1.0.md` for changes. [Online documentation](https://sslnexus.com/docs/) is also available.

## Security and licensing

Keystore encryption is optional. Automatic unlock supports unattended renewal. Protect the server, unlock key and backups separately. SSLNexus uses the Go Cryptographic Module v1.0.0. This module's validation does not constitute a separate FIPS validation of the entire SSLNexus product.

Features depend on the active licence and configured integrations. This repository distributes binary packages and customer documentation.

## Evaluation duration

New evaluations last 30 days from verified activation. Organisation owners and licence administrators can request an eligible one-time extension in Client Area under Evaluation options. The extension adds 60 days, giving 90 days in total from the original activation. Existing seven-day evaluations retain their original duration and are not eligible for this extension. Permanent Free and paid-licence grace periods are unchanged.

## Support conversations and attachments

Open a ticket or reply in Support and use the formatting toolbar or type Markdown. Format text, add code blocks, lists, quotes and links, and preview your message before sending. Pasted images are added as attachments. HTML content and externally hosted images are not displayed in messages.

Attach PNG/JPEG images or UTF-8 TXT, LOG, MD and JSON files. Each message supports up to four files, with a limit of 2 MiB per file and 4 MiB in total. Each ticket has a 32 MiB attachment allowance. HTML, SVG, executables, PDFs, archives and private-key PEM files are not accepted. Image metadata is removed. Attachments follow the ticket's access permissions.

Follow replies and ticket status in Support and receive email notifications. Sending messages does not deduct support time. Support usage history shows the recorded work and hours used.

Organisation administrators can select **Add diagnostic report**, review the report and confirm its attachment before sending. The report excludes secret files and certificate material. Larger logs are omitted. Operators and read-only users cannot generate it. The separate downloadable ZIP diagnostic bundle remains available.
