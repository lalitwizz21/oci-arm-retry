# OCI Always Free ARM VM Provisioner

GitHub Actions workflow that automatically provisions an Oracle Cloud Infrastructure (OCI) Always Free ARM VM (`VM.Standard.A1.Flex`).

## Triggers

- **Push**: Runs automatically on pushes to `main`.
- **Manual**: `workflow_dispatch` (supports overriding VM name, OCPUs, memory, boot volume, OS, and retry settings).
- **Scheduled**: Runs every 20 minutes, 24/7 (`*/20 * * * *`), with a concurrency lock (`oci-arm-vm-provision`, `cancel-in-progress: false`) so overlapping runs never stack up.
- **Jitter**: Sleeps a random `0–180s` at the start of each job before calling Oracle Cloud.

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

1. Sleeps a random jitter delay (`0–180s`) before calling Oracle Cloud.
2. Validates all required secrets and numeric inputs (secrets are scoped only to steps that need them).
3. Installs the OCI CLI in an isolated Python virtual environment.
4. Safely decodes `OCI_PRIVATE_KEY_BASE64`, verifies it is a PEM private key, writes it with `600` permissions, and creates `~/.oci/config` and `~/.oci/oci_cli_rc`.
5. Checks for existing non-terminated `VM.Standard.A1.Flex` instances in `OCI_COMPARTMENT_OCID` and exits `0` cleanly if one already exists.
6. Looks up the latest compatible ARM image (default: `Canonical Ubuntu` / `24.04 Minimal aarch64`).
7. Retries launching the VM (`1 OCPU` / `6 GB RAM` / `50 GB` boot volume by default) on `Out of host capacity` / `Out of capacity` errors, up to `max_attempts` (default `2`) with `retry_delay_seconds` (default `180`). If all attempts fail due to out of capacity and no instance is created, exits `1` so the run is marked as failed (the next scheduled run will retry).
8. Immediately exits `1` without retrying if the OCI API returns HTTP `429` (`TooManyRequests`) on any call.
9. Immediately exits `1` on any other non-capacity error (such as permission, authentication, quota/limit, or configuration errors).
10. Always removes temporary credential and key files when the job finishes.

### GitHub Actions Minutes Note

At `*/20 * * * *` (72 runs/day) with `0–180s` jitter and OCI CLI setup, a 24/7 schedule uses significantly more than the 2,000 free minutes/month quota on a **private** repo (~7,000+ min/month if running continuously). Standard `ubuntu-latest` minutes are unlimited on **public** repos.

> Note: The smaller default shape (`1 OCPU / 6 GB RAM`) improves claim odds during capacity shortages. Once provisioned, you can scale it up to `2 OCPUs / 12 GB` or `4 OCPUs / 24 GB` later in the Oracle Console (or override the defaults in a manual `workflow_dispatch` run). Once your VM is running, you can disable the scheduled workflow or leave it enabled (it will see the existing VM and exit immediately without launching a duplicate).
