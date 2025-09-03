# rsync Cheatsheet

A comprehensive guide to using rsync for file synchronization and transfers.

## Basic Concepts

- **rsync**: A fast, versatile file copying tool for local and remote transfers
- **Incremental Transfer**: Only transfer changed parts of files
- **Checksum**: Verify file integrity during transfer
- **Archive Mode**: Preserve permissions, timestamps, and other attributes
- **Dry Run**: Preview what would be transferred without actually doing it

## Installation

```bash
# Ubuntu/Debian
sudo apt-get install rsync

# macOS (already included)
rsync --version

# CentOS/RHEL
sudo yum install rsync

# Verify installation
rsync --version
```

## Basic Syntax

```bash
# Basic syntax
rsync [options] source destination

# Local to local
rsync source/ destination/

# Local to remote
rsync source/ user@host:destination/

# Remote to local
rsync user@host:source/ destination/
```

## Essential Options

```bash
# Archive mode (preserves everything)
rsync -a source/ destination/

# Verbose output
rsync -av source/ destination/

# Show progress
rsync -av --progress source/ destination/

# Dry run (preview only)
rsync -av --dry-run source/ destination/

# Delete files in destination that don't exist in source
rsync -av --delete source/ destination/
```

## File Synchronization

### Local Synchronization

```bash
# Sync directories (archive mode)
rsync -av /source/directory/ /destination/directory/

# Sync with progress and stats
rsync -av --progress --stats /source/ /destination/

# Sync and delete extra files
rsync -av --delete /source/ /destination/

# Sync specific file types
rsync -av --include="*.jpg" --exclude="*" /source/ /destination/

# Sync with compression
rsync -avz /source/ /destination/
```

### Remote Synchronization

```bash
# Sync to remote server
rsync -av /local/path/ user@server:/remote/path/

# Sync from remote server
rsync -av user@server:/remote/path/ /local/path/

# Sync with SSH key
rsync -av -e "ssh -i ~/.ssh/id_rsa" /local/ user@server:/remote/

# Sync with specific SSH port
rsync -av -e "ssh -p 2222" /local/ user@server:/remote/

# Sync with compression (good for slow connections)
rsync -avz /local/ user@server:/remote/
```

## Advanced Synchronization

### Backup Strategies

```bash
# Create incremental backups with hardlinks
rsync -av --link-dest=/backup/last/ /source/ /backup/current/

# Backup with timestamp
rsync -av /source/ /backup/$(date +%Y%m%d_%H%M%S)/

# Backup excluding certain directories
rsync -av --exclude='.git' --exclude='node_modules' /source/ /backup/

# Two-way sync (be careful!)
rsync -av --delete /dir1/ /dir2/
rsync -av --delete /dir2/ /dir1/
```

### Performance Optimization

```bash
# Use multiple threads
rsync -av --parallel=4 /source/ /destination/

# Limit bandwidth (KB/s)
rsync -av --bwlimit=1000 /source/ user@server:/destination/

# Skip files based on size
rsync -av --max-size=100m /source/ /destination/
rsync -av --min-size=1k /source/ /destination/

# Partial transfer resume
rsync -av --partial --progress /source/ /destination/
```

## Useful Options

### File Selection

```bash
# Include specific patterns
rsync -av --include="*.pdf" --exclude="*" /source/ /destination/

# Multiple includes/excludes
rsync -av \
    --include="*.jpg" \
    --include="*.png" \
    --exclude="*" \
    /source/ /destination/

# Exclude from file
rsync -av --exclude-from=exclude.txt /source/ /destination/

# Include from file
rsync -av --include-from=include.txt /source/ /destination/
```

### File Attributes

```bash
# Preserve all attributes
rsync -av /source/ /destination/

# Preserve specific attributes
rsync -rlptgoD /source/ /destination/

# Don't preserve timestamps
rsync -av --no-times /source/ /destination/

# Change ownership
rsync -av --chown=user:group /source/ /destination/

# Change permissions
rsync -av --chmod=644 /source/ /destination/
```

## Common Workflows

### Daily Backup Script

```bash
#!/bin/bash
# Daily backup script

SOURCE="/home/user/documents"
BACKUP="/backup/documents"
DATE=$(date +%Y%m%d)

# Create backup with timestamp
rsync -av --delete \
    --backup --backup-dir="$BACKUP/deleted_$DATE" \
    "$SOURCE/" "$BACKUP/current/"

# Log the operation
echo "Backup completed on $(date)" >> "$BACKUP/backup.log"
```

### Server Synchronization

```bash
#!/bin/bash
# Sync web content to multiple servers

CONTENT="/var/www/html"
SERVERS=("web1.example.com" "web2.example.com" "web3.example.com")

for server in "${SERVERS[@]}"; do
    echo "Syncing to $server..."
    rsync -av --delete \
        -e "ssh -o StrictHostKeyChecking=no" \
        "$CONTENT/" "deploy@$server:/var/www/html/"
done
```

### Development Environment Sync

```bash
# Sync development files (excluding build artifacts)
rsync -av \
    --exclude='.git/' \
    --exclude='node_modules/' \
    --exclude='*.log' \
    --exclude='dist/' \
    /local/project/ user@dev-server:/var/www/project/
```

## Best Practices

1. **Always Use Trailing Slashes Carefully**
   - `source/` copies contents of source
   - `source` copies the directory itself

2. **Test with Dry Run First**
   ```bash
   rsync -av --dry-run --delete /source/ /destination/
   ```

3. **Use Archive Mode for Most Cases**
   ```bash
   rsync -av /source/ /destination/
   ```

4. **Monitor Progress for Large Transfers**
   ```bash
   rsync -av --progress --stats /source/ /destination/
   ```

5. **Use Compression for Remote Transfers**
   ```bash
   rsync -avz /source/ user@server:/destination/
   ```

## Troubleshooting

```bash
# Check what would be transferred
rsync -av --dry-run --itemize-changes /source/ /destination/

# Verbose output for debugging
rsync -avv /source/ /destination/

# Skip files that can't be accessed
rsync -av --ignore-errors /source/ /destination/

# Handle permission issues
rsync -av --no-perms --no-owner --no-group /source/ /destination/

# Resume interrupted transfer
rsync -av --partial --progress /source/ /destination/
```

## Useful Commands

```bash
# Show detailed transfer statistics
rsync -av --stats /source/ /destination/

# Show what files would be deleted
rsync -av --delete --dry-run --itemize-changes /source/ /destination/

# Sync only newer files
rsync -av --update /source/ /destination/

# Sync and create backup of changed files
rsync -av --backup --backup-dir=/backup/changed /source/ /destination/

# Sync with checksum verification
rsync -av --checksum /source/ /destination/

# Copy files and then remove from source
rsync -av --remove-source-files /source/ /destination/
```

## Common Options Reference

```
-a, --archive          Archive mode (preserves almost everything)
-v, --verbose          Increase verbosity
-z, --compress         Compress during transfer
-r, --recursive        Recurse into directories
-u, --update           Skip files newer on destination
-n, --dry-run          Show what would be transferred
-p, --perms            Preserve permissions
-t, --times            Preserve timestamps
-g, --group            Preserve group
-o, --owner            Preserve owner
--delete               Delete extra files from destination
--exclude=PATTERN      Exclude files matching pattern
--include=PATTERN      Include files matching pattern
--progress             Show progress during transfer
--stats                Give some file transfer stats
--bwlimit=RATE         Limit bandwidth
--partial              Keep partially transferred files
```

## Security Considerations

1. **Use SSH for Remote Transfers**
   ```bash
   rsync -av -e "ssh -i ~/.ssh/id_rsa" /source/ user@server:/dest/
   ```

2. **Limit SSH Connection Options**
   ```bash
   rsync -av -e "ssh -o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null" /source/ user@server:/dest/
   ```

3. **Use rsync daemon with restricted access**
   ```bash
   rsync -av /source/ rsync://server/module/
   ```

4. **Avoid transferring sensitive files**
   ```bash
   rsync -av --exclude='*.key' --exclude='*.pem' /source/ /dest/
   ``` 