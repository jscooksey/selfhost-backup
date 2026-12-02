### selfhost-backup

Backup systems for Docker containers and volumes.

## Settings encryption key

Configure `SETTINGS_ENCRYPTION_KEY` as a protected Dockhand variable. The key
encrypts Duplicati settings, so it must remain stable unless a supported
configuration migration is planned. Back up the key with the Dockhand database.

Do not commit the key or copy it into logs or documentation.
