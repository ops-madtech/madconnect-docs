# SFTP (Source)

### SFTP Source – Connector Overview

SFTP (Secure File Transfer Protocol) is a secure, encrypted protocol for transferring files between systems over SSH. Use MadConnect to extract files from a directory on your SFTP server for seamless integration with your data and activation pipelines.

| Field              | Value                                                                                                                 |
| ------------------ | --------------------------------------------------------------------------------------------------------------------- |
| Source/Destination | Source                                                                                                                |
| Connector Type     | File-Based                                                                                                            |
| Data Type          | CSV / GZ / GZIP (standard pipelines); additionally JSON / JSONL / XLS / XLSX when used with a replication destination |
| Description        | Read files stored on an SFTP server directory and ingest them into MadConnect.                                        |

### Prerequisites

#### Authentication Method

MadConnect supports two secure methods to connect to your SFTP server (choose one):

1. **Credentials** — Hostname, Port, Username and Password for the SFTP account.
2. **Secret Key (Default)** — Hostname, Port, Username, and an unencrypted Private Key (RSA, ECDSA, Ed25519, or DSS format).

These must be provided by your SFTP server administrator, scoped to an account with access limited to the directory MadConnect needs to read.

#### Steps to Set Up Credentials for MadConnect

**Option A — Secret Key (Private Key)**

1.  Generate an SSH key pair (if one doesn't already exist):

    ```
    ssh-keygen -t rsa -b 4096 -f madconnect_sftp_key
    ```
2. Send the public key (`madconnect_sftp_key.pub`) to your SFTP server administrator to add to the service account's `authorized_keys`.
3. Confirm the account has read access limited to the target directory only.
4. Keep the private key unencrypted (no passphrase) — passphrase-protected keys are not supported.
5. Securely copy the full private key, including the `-----BEGIN ... PRIVATE KEY-----` / `-----END ... PRIVATE KEY-----` markers.

**Option B — Credentials (Username & Password)**

1. Request an SFTP service account from your server administrator.
2. Confirm the account has read access limited to the target directory only.
3. Securely obtain the Username and Password for this account.

### Connector Configuration (My Connectors → SFTP)

1. Log in to MadConnect
2. Navigate to **My Connectors**
3. Locate and Click on the **SFTP Tile (Source)**
4. Choose Authentication Type: **Credentials** or **Secret Key**
5. Enter Configuration Details (see the table below)
6. Save Configuration
7. Verify Connection is Marked as Configured/Active

#### Configuration Fields

| Field       | Credentials | Secret Key |
| ----------- | ----------- | ---------- |
| Hostname    | ✅           | ✅          |
| Port        | ✅           | ✅          |
| Username    | ✅           | ✅          |
| Password    | ✅           | —          |
| Private Key | —           | ✅          |

### Connection Configuration (When SFTP Is the Source)

When setting up a connection with SFTP as the source:

#### SFTP Source Fields

| Field | Description                                                                                                                                                                    |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Path  | Enter the Path where your files are located. This can be a folder prefix (e.g., `madconnect/new_changes/`) or a specific file path (e.g., `madconnect/new_changes/file1.csv`). |

### File Pickup Behavior

When initiating a manual transfer:

1. If a folder prefix is specified, MadConnect fetches all top-level supported files in that directory:
   * `.csv`, `.gz`, `.gzip` in standard pipelines
   * `.csv`, `.gz`, `.gzip`, `.json`, `.jsonl`, `.xls`, `.xlsx` when the destination is a replication destination
2. Subdirectories under the prefix are not scanned recursively.
3. If a specific file is provided, only that file is pulled (unsupported extensions are skipped, not errored).
