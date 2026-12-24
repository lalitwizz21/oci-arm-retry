# OCI Always Free ARM VM Provisioner

GitHub Actions workflow that automatically provisions an Oracle Cloud Infrastructure (OCI) Always Free ARM VM (`VM.Standard.A1.Flex`).

## Triggers

- **Manual**: `workflow_dispatch` (supports overriding VM name, OCPUs, memory, boot volume, OS, and retry settings).
- **Scheduled**: Runs every 15 minutes (`*/15 * * * *`) with concurrency protection so runs do not overlap.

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

1. Validates all required secrets and numeric inputs.
2. Installs the OCI CLI in an isolated Python virtual environment.
3. Safely decodes `OCI_PRIVATE_KEY_BASE64`, verifies it is a PEM private key, writes it with `600` permissions, and creates `~/.oci/config` and `~/.oci/oci_cli_rc`.
4. Checks for existing non-terminated `VM.Standard.A1.Flex` instances in `OCI_COMPARTMENT_OCID` and exits cleanly if one already exists.
5. Looks up the latest compatible ARM image (default: Canonical Ubuntu 24.04).
6. Retries launching the VM on `Out of host capacity` / `Out of capacity` errors, up to `max_attempts` (default `12`) with `retry_delay_seconds` (default `60`).
7. Immediately exits with a failure status on any non-capacity error (such as permission, authentication, quota/limit, or configuration errors).
8. Always removes temporary credential and key files when the job finishes.

> Note: Once your VM is successfully provisioned, you can disable the scheduled workflow or leave it enabled (it will see the existing VM and exit immediately without launching a duplicate).
