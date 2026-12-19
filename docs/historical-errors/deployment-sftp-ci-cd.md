# Deployment & CI/CD SFTP

| Error Class / Technical Challenge | Root Cause (Abstract) | Preventive Action / Architectural Pattern |
| :--- | :--- | :--- |
| **Protocol Mismatch in FTP Action** | Using FTP-only actions (e.g. `SamKirkland/FTP-Deploy-Action` backed by `basic-ftp`) with `protocol: sftp` fails validation immediately. | Use `lftp` for SFTP CI/CD (`lftp mirror --reverse --delete --parallel=N`) and restrict sync strictly to `./public/`. |
| **SFTP Root Path Canonicalization** | Raw `sftp put -r` with absolute paths (`/public_html/`) fails when master users land in account home directories (`/usr/home/user/`) and does not create missing parent trees. | Use relative remote paths configured via GitHub Secrets (`HETZNER_SFTP_HOST`, `HETZNER_SFTP_USER`, `HETZNER_SFTP_PASSWORD`, `HETZNER_REMOTE_DIR`). |
| **lftp Interactive Auth Syntax** | Passing `-u` to `open` inside `lftp` fails (`Unknown command '-p'`). | Declare credentials with `user "$USER" "$PASS"` prior to `open -p "$PORT" sftp://$HOST`. |
| **Paramiko Key-Probing Rejection** | `SSHClient.connect()` probes local SSH keys and agent before password auth, causing strict SFTP servers to drop the handshake. | In Python SFTP scripts (`scripts/deploy_sftp.py`), invoke `Transport.auth_password()` directly; never store plain-text credentials in code. |
