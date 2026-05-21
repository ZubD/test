## Dosvid Automated Backup Script

A robust Bash script designed to automate backups for web projects (e.g., Laravel). It handles file archiving, MariaDB database dumping, local/remote backup rotation, and secure transfer via SCP.

### Prerequisites

* **OS:** Linux
* **Privileges:** Must be executed as `root` (via `sudo`).
* **Dependencies:** `zip`, `mariadb-dump` (or `mysqldump`), `php`.
* **Remote Upload:** Passwordless SSH authentication (SSH keys) must be configured between the local `root` user and the remote backup server.
* **Project Structure:** Requires a `.env` file in the webroot directory containing `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD`.

### Usage

Run the script with `sudo` and provide the required parameters:

```bash
sudo ./dosvid_backup.sh [options]

```

### Options

| Flag | Long Option | Description | Default Value |
| --- | --- | --- | --- |
| `-a` | `--action` | Specify the action to perform (currently only `BACKUP` is supported). | `BACKUP` |
| `-n` | `--number` | Number of recent backups to keep. Set to `0` to disable rotation. | `0` |
| `-w` | `--webroot` | Absolute path to the project's root directory. | `/usr/share/nginx/html` |
| `-d` | `--dir` | Absolute path to the backup storage directory (used both locally and remotely). | `/home/dosvid/dosvid_backups` |
| `-s` | `--server` | Remote server IP or hostname for SCP upload. | *None* (Skips upload) |
| `-u` | `--user` | SSH username for the remote server. | *None* (Skips upload) |
| `-h` | `--help` | Show the help message and exit. |  |

### Examples

**1. Local Backup with Rotation**
Create a backup, store it locally, and keep only the 5 most recent backups:

```bash
sudo ./dosvid_backup.sh -w /var/www/myproject -d /opt/backups -n 5

```

**2. Local & Remote Backup with Rotation**
Create a backup, keep the 7 most recent copies locally, upload the archive to a remote server, and perform the same rotation (keeping 7) on the remote server:

```bash
sudo ./dosvid_backup.sh -w /var/www/myproject -d /opt/backups -n 7 -s 192.168.1.100 -u backup_user

```

### Logging

All backup operations and errors are logged to:
`/var/log/dosvid/dosvid_backup_log.txt`
