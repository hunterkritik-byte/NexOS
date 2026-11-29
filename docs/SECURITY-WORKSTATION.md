# NexOS Security Workstation

NexOS Security Edition is a Debian/XFCE workstation profile for defensive security work, system administration, privacy, incident response, and authorized security testing.

It is not an anonymity product, a penetration-testing certification, or a guarantee that a system is secure.

## Included defensive capabilities

### Host hardening and auditing
- **AppArmor** — mandatory access control; inspect loaded profiles with `aa-status`.
- **UFW / nftables** — host firewall management and rules inspection.
- **auditd** — Linux audit event collection.
- **Lynis** — local security configuration auditing.
- **AIDE** — file integrity monitoring (initialize and maintain its database deliberately).
- **debsums** — verify installed package file checksums where package checksums are available.
- **Fail2ban** — service log monitoring and temporary ban actions when explicitly configured.

### Malware and file analysis
- **ClamAV** — on-demand malware scanning.
- **YARA** — rule-based identification of file patterns. Use trusted, reviewed rules.
- **Sleuth Kit / TestDisk** — disk and filesystem investigation and recovery.

### Network visibility
- **Wireshark / TShark / tcpdump** — inspect traffic on interfaces and networks where the user has authorization.
- **lsof** — inspect local open files and sockets.
- **jq** — parse structured JSON output.

### Privacy, backups, and developer support
- **KeePassXC** — local password vault.
- **cryptsetup** — Linux disk encryption management.
- **NexOS Secure Backup (Déjà Dup)** — graphical encrypted, incremental backup and restore workflow. Users choose destinations, passphrases, and schedules; backups are not started automatically.
- **strace / gdb** — local application debugging and troubleshooting.

## NexOS Security Audit

Open **NexOS Security Audit** from the XFCE application menu, or run:

```sh
nexos-security-audit
```

The utility performs read-only local checks for:
- OS and kernel details
- locally available package upgrade metadata
- AppArmor status
- UFW and nftables status
- auditd, Fail2ban, and unattended-upgrades service state
- ClamAV, YARA, Lynis, and AIDE availability
- local listening sockets

Some checks may need administrator privileges for complete output. The script does not alter firewall rules, start services, run remote scans, or change system configuration.

## Secure backups

Open **NexOS Secure Backup** from the XFCE application menu or run `deja-dup`. Configure a separate backup destination, enable encryption, store the passphrase separately, and test restoring a small file before relying on the backup. See [NexOS Secure Backup](NEXOS-SECURE-BACKUP.md) for the setup guide.

## Safe operating defaults

1. Keep AppArmor enabled and review profile status after major changes.
2. Configure firewall rules for the actual device role; do not blindly enable a firewall over a remote session.
3. Keep security updates enabled and review package changes before applying them.
4. Update ClamAV signatures through the packaged updater before relying on a scan.
5. Initialize AIDE only after establishing a known-good system baseline.
6. Treat audit output as evidence for review, not a definitive security verdict.
7. Capture or inspect network traffic only on networks and devices you own or are authorized to assess.
8. Keep credentials, private keys, packet captures, and forensic images out of public issue reports.
9. Keep at least one backup copy disconnected when it is not being updated, and test restoration regularly.

## Scope and limitations

The initial workstation profile focuses on defensive administration and local analysis. It does not automatically configure every service, enable every tool, or launch scans at boot. Firewall, Fail2ban, AIDE, and audit policies should be deliberately configured and tested for each release.

NexOS remains a Debian-based Linux distribution using the Debian Linux kernel and XFCE. The separate NexKernel research project is not used as the kernel for this edition.
