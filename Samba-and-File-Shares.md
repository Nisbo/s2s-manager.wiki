# Samba and File Shares

**English** | [[Deutsch|DE - Samba und Dateifreigaben]]

## Scope and safety

Select **[26] Samba / File Shares**. Samba is optional and opening the menu installs or changes nothing. Version 2.2.0 manages standalone Debian file-server basics; it intentionally does not manage per-user `[homes]` policies, printers, Active Directory, guest shares, SMB1 or recursive permission rewrites.

Backups are stored under `/root/s2s-manager/samba/backups/`. Manager-owned shares live in `/etc/samba/s2s-manager-shares.conf`, included once from `[global]` in `/etc/samba/smb.conf`. Every write is validated with `testparm` before reload; failed create/take-over validation is rolled back.

## Share inventory

The effective `testparm -s` configuration is classified as:

- `SYSTEM`: `[homes]`, `[printers]`, `[print$]` and runtime `IPC$`
- `EXTERNAL`: a static share not owned by the manager
- `S2S`: a manager state entry and matching `# S2S-SHARE:` block

`[homes]` is one dynamic template. A runtime share such as `macbook` points to that user's Linux home and is not imported as a separate static share.

## Take over an external share

The manager accepts take-over only when the raw section occurs in exactly one Samba configuration source. It backs up the source, main configuration and manager include, removes the original block and stores the complete effective `testparm` block with an S2S marker. Ambiguous or system shares remain unchanged. Configuration rejection triggers automatic rollback.

## Shared group workspace

New manager shares use a path below `/srv`, an existing or explicitly created Linux group, and an existing owner. The standard profile uses authenticated group access, `read only = no`, `force group`, file mode `0660` and directory mode `2770`. Members can create, modify and delete shared content. Guest access is not enabled.

Editing converts the selected manager share to this standard profile but does not change existing contents. Removing a share deletes only its configuration/state; its directory and files remain.

## Users

Supported choices are an existing Linux user, a new normal Linux user, or a Samba-only Linux account with `/usr/sbin/nologin`. Passwords are entered directly through `smbpasswd`. The manager can change the Samba password, enable/disable the Samba account, add/remove group membership and delete only the Samba account while retaining the Linux account and files.

## Permissions, firewall and diagnostics

The permission check displays effective path, access restriction, force group and root directory owner/mode. For a managed share it can repair only the root group and mode to `2770`; contents are never recursively rewritten.

SMB normally uses TCP 445. Menu entry **13** provides a dedicated Samba firewall flow: TCP, port 445, the permanent lifetime and the rule description are pre-filled. It lists configured remote S2S networks and the managed WireGuard client network, marks sources already allowed, and also accepts a custom trusted IPv4/CIDR. Tunnel transfer networks, Docker networks and public `any` access are deliberately not offered. Provider firewall rules remain separate.

Diagnostics check `smbd` active/enabled state, `testparm`, TCP 445, Samba user database, manager include and recent journal entries. Validate/reload never reloads an invalid configuration.
