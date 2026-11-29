# NexOS Secure Backup

NexOS Security Edition includes **Déjà Dup** as its graphical backup and restore application.

The Debian 13 (Trixie) package is available for amd64. It supports local and remote backup destinations, encryption, incremental backups, and scheduled backups. See the [Debian package information](https://packages.debian.org/trixie/deja-dup).

## Open the application

Choose **NexOS Secure Backup** from the XFCE application menu, or run:

```sh
deja-dup
```

## Recommended first-time setup

1. Connect a separate external drive or choose a trusted backup destination.
2. Select the personal folders and files that matter to you.
3. Enable encryption when configuring the backup.
4. Create a strong backup passphrase and store it separately in a safe place.
5. Choose a schedule that suits your needs.
6. Complete the first backup and confirm that the application reports success.
7. Test restoring a small, non-critical file to a temporary folder.

## Recovery and safety notes

- A backup is not verified until you have tested restoring from it.
- Keep at least one backup copy disconnected from the computer when it is not being updated.
- Do not keep the only copy of the encryption passphrase on the same drive as the backup.
- Protect remote backup credentials and avoid sharing backup links publicly.
- Before restoring a large set of files, check the destination carefully to avoid overwriting newer data.
- NexOS does not start backups automatically on first boot. Users choose the destination, folders, encryption, and schedule themselves.

This feature is a graphical front end to the Debian-packaged backup software; it is not a custom backup engine or a guarantee against data loss.
