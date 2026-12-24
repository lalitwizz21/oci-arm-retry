# OCI Always Free ARM VM Provisioner

GitHub Actions workflow that automatically provisions an Oracle Cloud Infrastructure (OCI) Always Free ARM VM (`VM.Standard.A1.Flex`).

## Triggers

- **Manual**: `workflow_dispatch` (supports overriding VM name, OCPUs, memory, boot volume, OS, and retry settings).
- **Scheduled**: Runs hourly during **1:00 AM – 6:00 AM IST** (`19:30–00:30 UTC`) with concurrency protection so runs do not overlap:
  - `30 19-23 * * *` (1:00 AM, 2:00 AM, 3:00 AM, 4:00 AM, and 5:00 AM IST)
  - `30 0 * * *` (6:00 AM IST)
- **Hard cutoff**: Scheduled runs exit `0` cleanly if started late or running past `00:30 UTC` (6:00 AM IST). Manual `workflow_dispatch` runs bypass this window check.

## Required GitHub Secrets

Configure these under **Settings → Secrets and variables → Actions**:

| Secret | Description |
| --- | --- |
| `OCI_USER_OCID` | OCID of the OCI user |
| `OCI_TENANCY_OCID` | OCID of the OCI tenancy |
| `OCI_FINGERPRINT` | API signing key fingerprint |
| `OCI_REGION` | Home region identifier (e.g., `us-ashburn-1`, `ap-hyderabad-1`) |
| `OCI_PRIVATE_KEY_BASE64` | Base64-encoded contents of your OCI API private key (`.pem`) |
| `OCI_COMPARTMENT_OCID` | Compartment OCID where the VM will be launched |
| `OCI_SUBNET_OCID` | Subnet OCID for the VM primary VNIC |
| `OCI_AVAILABILITY_DOMAIN` | Exact availability domain string (e.g., `AbCd:US-ASHBURN-AD-1`) |
| `OCI_SSH_PUBLIC_KEY` | SSH public key to authorize on the VM |

### Encoding the Private Key

```bash
base64 -w 0 ~/.oci/oci_api_key.pem
```

On macOS:

```bash
base64 -i ~/.oci/oci_api_key.pem | tr -d '\n'
```

## Behavior

1. For scheduled runs, checks that the current UTC time is within `19:30–00:30 UTC` (1:00 AM – 6:00 AM IST) and exits `0` immediately if outside the window.
2. Validates all required secrets and numeric inputs.
3. Installs the OCI CLI in an isolated Python virtual environment.
4. Safely decodes `OCI_PRIVATE_KEY_BASE64`, verifies it is a PEM private key, writes it with `600` permissions, and creates `~/.oci/config` and `~/.oci/oci_cli_rc`.
5. Checks for existing non-terminated `VM.Standard.A1.Flex` instances in `OCI_COMPARTMENT_OCID` and exits cleanly if one already exists.
6. Looks up the latest compatible ARM image (default: Canonical Ubuntu 24.04).
7. Retries launching the VM (`1 OCPU` / `6 GB RAM` / `50 GB` boot volume by default) on `Out of host capacity` / `Out of capacity` errors, up to `max_attempts` (default `3`) with `retry_delay_seconds` (default `30`), re-checking the 6:00 AM IST cutoff before each attempt.
8. Immediately exits with a failure status on any non-capacity error (such as permission, authentication, quota/limit, or configuration errors).
9. Always removes temporary credential and key files when the job finishes.

### GitHub Actions Minutes Budget

With `timeout-minutes: 6`, `max_attempts: 3`, and `retry_delay_seconds: 30`, each scheduled run takes roughly 2–3 minutes (~12–18 mins/day, or ~360–540 mins/month max), leaving headroom in the 2,000 free minutes/month quota for CI and Docker builds.

> Note: The smaller default shape (`1 OCPU / 6 GB RAM`) improves claim odds during capacity shortages. Once provisioned, you can scale it up to `2 OCPUs / 12 GB` or `4 OCPUs / 24 GB` later in the Oracle Console (or override the defaults in a manual `workflow_dispatch` run). Once your VM is running, you can disable the scheduled workflow or leave it enabled (it will see the existing VM and exit immediately without launching a duplicate).
