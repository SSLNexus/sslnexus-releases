# SSLNexus Client Server 2.0.0 r2

19 December 2026

Read the [2.0.0 release notes](https://github.com/SSLNexus/sslnexus-releases/releases/tag/v2.0.0-r2) for version details. The packages include the host maintenance guide in `/usr/share/doc/ssl-nexus/HOST_MAINTENANCE.md`.

SSLNexus is a self-hosted certificate management platform for issuing, deploying, renewing, discovering and managing certificates across Linux, Windows and application environments. Certificate keys and CA credentials remain within customer infrastructure.

**Upgrading from 2.0.0 r1?** [Follow the native upgrade steps](#upgrade-from-200-r1-to-r2) before installing.

## Downloads

Download the package for your Linux server from the [2.0.0 release](https://github.com/SSLNexus/sslnexus-releases/releases/tag/v2.0.0-r2).

| Server | Package |
| --- | --- |
| Debian 12/13 and Ubuntu 22.04/24.04/26.04, amd64 | `ssl-nexus_2.0.0-2_amd64.deb` |
| RHEL/AlmaLinux/Rocky/Oracle Linux/CentOS Stream 9/10, x86_64 | `ssl-nexus-2.0.0-2.x86_64.rpm` |

The Client Server runs on Linux and manages supported Windows targets remotely. Releases include checksums, OpenPGP signatures and a CycloneDX software bill of materials. Verify the signing-key fingerprint through a trusted SSLNexus channel before trusting a downloaded key.

## Changes in 2.0.0 revision 2

- **Controller HA.** Run two active controllers with a third voting host. Review PostgreSQL replication and quorum, request a planned writer switch and inspect HA actions in Operational Audit.
- **Active-standby recovery.** Use a second controller as a streaming standby. Review replication and file synchronisation before an administrator-led switchover. Settings shows the selected mode once enrolment begins.
- **System maintenance.** Review the schedule, backup destination, playbook and alerts together. Verify backup access before an update. On an active pair, follow each controller’s progress and see the partner’s pending window and outstanding tasks.
- **Firewall and email.** Verify network access between enrolled members over IPv4 or IPv6. Review changes before applying them to a partner. Administrators can approve sharing mail settings and use the partner for maintenance alerts when the local SMTP route is unavailable.
- **Licensing and recovery.** Submit a recovery request from a reinstalled controller. A signed Enterprise installation can check in while retaining its local licence and Client Area connection.
- **Administration.** Updated Overview, Settings, Internal ACME CA, MSP Clients, Deployment Targets and audit views bring status and actions together. The dashboard and `ssl-nexus --version` show the package revision.
- **Installation.** Linux packages provide a pinned Ansible runtime. Upgrades verify the running revision and check PostgreSQL readiness. Existing administrators return to sign-in after an upgrade.

**Customer Relay 1.0.2** is available as a separate [Linux or Windows installation](https://sslnexus.com/releases/relay-1.0.2/). It adds Microsoft AD CS over CES HTTPS, Google Trust Services ACME and an updated management console. Upgrading the Client Server leaves customer Relay installations unchanged.

## Changes in 2.0.0 revision 1

- Automate certificate issuance, renewal, replacement, deployment and supported revocations through Management API v1 on every licence tier. Limit each access key by estate, target, permission and expiry.
- Issue and renew Let’s Encrypt certificates, including wildcards, with DNS-01. Connect Cloudflare, Amazon Route 53, OVHcloud, PowerDNS Authoritative, ClouDNS or Infoblox NIOS. Indusface zones can delegate validation by CNAME to a connected zone.
- Choose when a certificate renews using either the percentage of its lifetime remaining or a fixed number of days before expiry.
- See which renewal policies may be affected by shorter public certificate lifetimes and how much time each policy allows for recovery.
- Deploy certificates to PRTG on Windows and use a signed licence file for eligible offline Enterprise installations.

## Upgrade from 2.0.0 r1 to r2

Use the signed native package for this upgrade. The r1 dashboard can show the release notice, but its Prepare upgrade action looks for the package under the original GitHub tag. Retrying it will not install r2.

These steps apply to standalone servers installed from the original r1 DEB on Debian 13 or RPM on AlmaLinux 10. For a source installation or an existing HA pair, follow the procedure for that installation. Do not run a standalone upgrade on one member of a cluster.

Before continuing, check the installed version with `sudo /usr/bin/ssl-nexus-server --version-json`. Confirm version `2.0.0` and revision `1`. Schedule downtime, finish active jobs and take a separate, tested backup. Retain the [original package](https://github.com/SSLNexus/sslnexus-releases/releases/tag/v2.0.0) and any decryption identity separately from the backup.

In a new private directory, download the four files for your package from the [r2 release](https://github.com/SSLNexus/sslnexus-releases/releases/tag/v2.0.0-r2). You need the DEB or RPM, its matching `.asc` signature, `SHA256SUMS-r2` and `SHA256SUMS-r2.asc`. Run only the line for your platform in Bash.

```bash
# Debian 13
package=ssl-nexus_2.0.0-2_amd64.deb

# AlmaLinux 10
package=ssl-nexus-2.0.0-2.x86_64.rpm
```

In the same shell, verify the signatures and checksum with the key installed by r1.

```bash
(
  set -euo pipefail
  case "$package" in
    ssl-nexus_2.0.0-2_amd64.deb|ssl-nexus-2.0.0-2.x86_64.rpm) ;;
    *) echo 'Select the r2 DEB or RPM first.' >&2; exit 1 ;;
  esac
  export PATH="/usr/libexec/ssl-nexus/runtime:$PATH"
  key=/usr/share/ssl-nexus/release-signing.asc
  expected=74BF4A349C301928FC648E143D8BF961F5457F79
  export GNUPGHOME
  GNUPGHOME=$(mktemp -d)
  trap 'rm -rf -- "$GNUPGHOME"' EXIT
  actual=$(gpg --batch --with-colons --show-keys "$key" |
    awk -F: '$1=="pub"{p=1} $1=="fpr" && p{print $10; p=0}')
  [[ "$actual" == "$expected" ]] || { echo 'Unexpected signing key.' >&2; exit 1; }
  ring="$GNUPGHOME/release.gpg"
  gpg --batch --dearmor --output "$ring" "$key"
  gpg --batch --no-auto-key-retrieve --no-default-keyring --keyring "$ring" --verify SHA256SUMS-r2.asc SHA256SUMS-r2
  awk -v file="$package" 'NF==2 && $2==file {print $1 "  " file; n++} END{exit n!=1}' SHA256SUMS-r2 |
    sha256sum --strict --check -
  gpg --batch --no-auto-key-retrieve --no-default-keyring --keyring "$ring" --verify "$package.asc" "$package"
  echo "Verified $package"
)
```

Continue only if the last line says **Verified** followed by the exact package filename. If verification fails, stop. Keep the installed public key in place.

On Debian 13, review the proposed transaction before accepting.

```bash
sudo apt-get --no-remove install ./ssl-nexus_2.0.0-2_amd64.deb
```

On AlmaLinux 10, import the verified installed key and require a signed local RPM.

```bash
sudo rpmkeys --import /usr/share/ssl-nexus/release-signing.asc &&
sudo dnf --setopt=localpkg_gpgcheck=1 upgrade ./ssl-nexus-2.0.0-2.x86_64.rpm
```

After the package manager finishes, run these checks.

```bash
sudo /usr/bin/ssl-nexus-server --version-json
curl --noproxy '*' -fsS http://127.0.0.1:8080/api/version
curl --noproxy '*' -fsS http://127.0.0.1:8080/readyz
sudo systemctl is-active ssl-nexus.service ssl-nexus-maintenance.service
sudo nginx -t
sudo ssl-nexus-admin preflight
sudo ssl-nexus-admin security verify --json
```

Confirm that both version checks return `2.0.0` and revision `2`, the PostgreSQL readiness response says `ready`, both services are active and the checks pass. Sign in with your existing account and verify the organisation, licences, certificate inventory, deployment targets and backup settings. Create and verify a new backup.

A native upgrade does not create a dashboard rollback job. If the upgrade fails, preserve the files under `/var/backups/ssl-nexus/package-upgrades/` and check the installed package and running version before retrying. Recovery needs the matching previous package and data. Encrypted archives require the separate decryption identity. Restoring a backup discards later changes.

## New installations

Verify the release signatures before installing the package for your platform.

Debian / Ubuntu:

```bash
sudo apt install ./ssl-nexus_2.0.0-2_amd64.deb
```

RHEL-compatible Linux:

Before the first RPM installation, confirm the full fingerprint of `SSLNexus-Release-Signing.asc` through an independently trusted SSLNexus channel: `74BF4A349C301928FC648E143D8BF961F5457F79`. Import only the verified key, verify the native RPM signature, then install with local signature enforcement.

```bash
gpg --show-keys --with-fingerprint SSLNexus-Release-Signing.asc
sudo rpmkeys --import SSLNexus-Release-Signing.asc
rpmkeys --checksig --verbose ./ssl-nexus-2.0.0-2.x86_64.rpm
sudo dnf --setopt=localpkg_gpgcheck=1 install ./ssl-nexus-2.0.0-2.x86_64.rpm
```

Stop if the fingerprint or signature is not valid. See the installation guide for the automatically verified RPM installer kit.

After installation or upgrade:

```bash
sudo ssl-nexus-admin preflight
sudo ssl-nexus-admin security verify --json
```

Confirm **2.0.0 revision 2** in the dashboard. See the [documentation](https://sslnexus.com/docs/) and the [SSLNexus website](https://sslnexus.com) for setup and supported integrations. Installation and upgrade guides are also included with the packages.

## Security and licensing

Keystore encryption is optional. Automatic unlock supports unattended renewal; protect the server, unlock key and backups separately. SSLNexus uses the Go Cryptographic Module v1.0.0; this module's validation does not constitute a separate FIPS validation of the entire SSLNexus product.

Features depend on the active licence and configured integrations. This repository distributes binary packages and customer documentation.

## Evaluation duration

New evaluations last 30 days from verified activation. Organisation owners and licence administrators can request an eligible one-time extension in Client Area under Evaluation options. The extension adds 60 days, giving 90 days in total from the original activation. Existing seven-day evaluations retain their original duration and are not eligible for this extension. Permanent Free and paid-licence grace periods are unchanged.

## Support conversations and attachments

Open a ticket or reply in Support and use the formatting toolbar or type Markdown. Format text, add code blocks, lists, quotes and links, and preview your message before sending. Pasted images are added as attachments. HTML content and externally hosted images are not displayed in messages.

Attach PNG/JPEG images or UTF-8 TXT, LOG, MD and JSON files. Each message supports up to four files, with a limit of 2 MiB per file and 4 MiB in total. Each ticket has a 32 MiB attachment allowance. HTML, SVG, executables, PDFs, archives and private-key PEM files are not accepted. Image metadata is removed. Attachments follow the ticket's access permissions.

Follow replies and ticket status in Support and receive email notifications. Sending messages does not deduct support time. Support usage history shows the recorded work and hours used.

Organisation administrators can select **Add diagnostic report**, review the report and confirm its attachment before sending. The report excludes secret files and certificate material; larger logs are omitted. Operators and read-only users cannot generate it. The separate downloadable ZIP diagnostic bundle remains available.

## Application package platform scope

The r2 native packages target Debian 12/13 and Ubuntu 22.04/24.04/26.04 (amd64), plus RHEL, AlmaLinux, Rocky Linux, Oracle Linux and CentOS Stream 9/10 (x86_64). Signed in-product upgrades are limited to the operating-system identifiers included in the signed UPDATE-2.json manifest. EL8 is excluded: the RPM currently requires glibc >= 2.34. Recognition by the source installer alone is not a guarantee that a native package will install. Verify package prerequisites and run production-path qualification on the destination distribution before enabling an upgrade.

Before trusting a new signing key, compare its full fingerprint with an independently trusted copy. Open the official GitHub release repository directly at https://github.com/SSLNexus/sslnexus-releases and check the publisher's signing information. If the fingerprint cannot be independently confirmed there or through an established SSLNexus support contact, stop. Downloading a package, key and matching fingerprint from the same website does not independently authenticate the publisher.
