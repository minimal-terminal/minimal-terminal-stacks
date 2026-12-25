# Linux Permissions & Access Control Cheat Sheet

Essential reference guide for managing file permissions, ownership, and special access modes in Linux environments and Docker volume mounts.

## 01. Numeric (Octal) Permission Mapping

Permissions are calculated by summing the values of individual read, write, and execute flags for User (Owner), Group, and Others.

- **Read (r)**: `4`
- **Write (w)**: `2`
- **Execute (x)**: `1`
- **No Permission**: `0`

### Common Octal Presets
| Octal | Symbolic | Description | Use Case |
| :--- | :--- | :--- | :--- |
| `755` | `rwxr-xr-x` | Owner full, others read/execute | Standard directories & scripts |
| `644` | `rw-r--r--` | Owner read/write, others read-only | Standard configuration files |
| `700` | `rwx------` | Owner full access only | Private directories & SSH keys (`~/.ssh`) |
| `600` | `rw-------` | Owner read/write only | Sensitive files & private keys (`id_rsa`) |
| `777` | `rwxrwxrwx` | Full access for everyone | Avoid in production (insecure) |

---

## 02. Symbolic Notation (`chmod` & `chown`)

Modify permissions by specifying the target, operator, and mode.

### Target Operators
- `u` = User (Owner)
- `g` = Group
- `o` = Others
- `a` = All (u+g+o)

### Operators
- `+` = Add permission
- `-` = Remove permission
- `=` = Assign exact permission

### Practical Examples
```bash
# Give execution rights to the file owner
chmod u+x deploy.sh

# Recursively remove write access for 'others' on a web root
chmod -R o-w /var/www/html

# Set strict read/write for owner and read for group on a config file
chmod ug=rw,o=r app.env

# Change file ownership to user 'appuser' and group 'docker'
sudo chown -R appuser:docker /opt/app-data
```

---

## 03. Special Permissions & Flags

Advanced permission bits used for privilege escalation management and secure multi-user directories.

| Octal / Symbol | Name | Description | Practical Example |
| :--- | :--- | :--- | :--- |
| `4000` / `s` | **SUID** (Set User ID) | Executes file with the permissions of the file owner rather than the executing user. | `chmod u+s /usr/bin/passwd` |
| `2000` / `s` | **SGID** (Set Group ID) | Files created within a directory inherit the directory's group. Essential for shared team folders. | `chmod g+s /srv/shared_team` |
| `1000` / `t` | **Sticky Bit** | Restricts file deletion within a directory. Only the file owner, directory owner, or root can delete files. | `chmod +t /tmp` |

---

## 04. Troubleshooting Docker Volume Permission Mismatches

When self-hosted Docker containers fail to write to mounted volumes due to UID/GID mismatches between the host system and the container user:

1. **Inspect container user ID**:
   ```bash
   docker exec -it <container_name> id
   ```

2. **Match host directory ownership to container user**:
   ```bash
   # If container runs as user 1000:1000
   sudo chown -R 1000:1000 /path/to/host/volume
   ```

3. **Enforce correct directory permissions**:
   ```bash
   find /path/to/host/volume -type d -exec chmod 755 {} \;
   find /path/to/host/volume -type f -exec chmod 644 {} \;
   ```