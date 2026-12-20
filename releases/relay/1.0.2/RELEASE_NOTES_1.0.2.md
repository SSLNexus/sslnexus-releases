# SSLNexus Customer Relay 1.0.2

19 December 2026

Customer Relay connects a customer’s certificate authorities to an MSP without requiring the customer to run a full SSLNexus Client Server. The Relay initiates the connection. Customers keep control of CA credentials, DNS access and which requests they approve.

## What changed

- **Certificate authorities.** Connect to Microsoft AD CS through Certificate Enrollment Web Service (CES) over HTTPS, or use Google Trust Services through ACME. Connection tests distinguish reaching the service from verifying credentials and permissions.
- **Request history.** Review the vendor, certificate names, requested validity and original signing request together. If a CA response is lost, check the existing order with the CA and record its outcome before submitting another request.
- **Customer approvals.** The Relay accepts MSP assertions backed by an Authority-signed offline licence. Existing trust checks, channel permissions and approval policies still apply. Renewing a channel lease preserves customer decisions.
- **Management console.** Windows and Linux share the same navigation, direct links, light and dark themes and read-only views. Channel status and last poll are displayed separately. The expiry view excludes revoked certificates and counts the latest certificate for each identity.
- **Accounts and audit.** Audit history identifies the action and the account or channel involved. Administrators can return to sign-in after saving MFA recovery codes.

## How it works with Client Server 2.0.0 r2

An MSP can send a certificate request through a paired channel and receive the issued certificate. The Relay does not deploy certificates to applications. Customers who run SSLNexus can use **External MSPs** on their own Client Server for customer-side deployment workflows.

The Relay has a separate installer and upgrade cycle. Updating the MSP’s Client Server leaves customer Relay installations unchanged.

## Choose a package

| Platform | File |
| --- | --- |
| Debian or Ubuntu, amd64 | `sslnexus-authority-relay_1.0.2_amd64.deb` |
| Enterprise Linux 10, x86_64 | `sslnexus-authority-relay-1.0.2-1.el10.x86_64.rpm` |
| Windows, x64 | `SSLNexus-Authority-Relay-1.0.2-windows-amd64-Setup.exe` |

Use the [Relay 1.0.2 release](https://github.com/SSLNexus/sslnexus-releases/releases/tag/relay-v1.0.2). Verify the package checksum and detached OpenPGP signature against a trusted release key. The OpenPGP signature is separate from Windows publisher verification.

## Installation and upgrades

For a new Linux installation, install the native package and run `sudo sslnexus-relay-setup`. On Windows, run the Setup executable as an administrator. See the [Relay setup guide](https://sslnexus.com/docs/relay/) for the management endpoint, pairing and policy settings.

Before upgrading, stop the Relay for a consistent backup of its complete state and configuration. Preserve the vault recovery material and the original service identity. Upgrade in place using the same package type. If the service was deliberately stopped, start it when ready. Verify the existing sign-in, channel identity, last poll and CA connections. Check pending requests before approving new work.
