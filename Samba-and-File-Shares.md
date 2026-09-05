# Samba and File Shares

**English** | [[Deutsch|DE - Samba und Dateifreigaben]]

## Scope and safety

Select **[26] Samba / File Shares**. Samba is optional and opening the menu installs or changes nothing. Samba management, introduced in the 2.2 series and expanded in 2.3, covers standalone Debian file-server basics. It intentionally does not manage per-user `[homes]` policies, printers, Active Directory, guest shares, SMB1 or recursive permission rewrites.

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

New manager shares use a path below `/srv`, an existing or explicitly created Linux group, and an existing owner. Groups already referenced by Samba shares are presented as a numbered selection with their member counts; another existing group or a new safe group can be entered explicitly. The standard profile uses authenticated group access, `read only = no`, `force group`, file mode `0660` and directory mode `2770`. Members can create, modify and delete shared content. Guest access is not enabled.

Editing can repoint the Samba share name to another existing directory below `/srv` and can change the allowed/forced group. It does not rename, move, create or link a directory. Before confirmation the manager shows a current/new settings table, the complete effective current block and the complete new manager block. Saving converts the selected share to the standard profile; options absent from the new block are not retained. Existing contents, ownership and group memberships are not changed. Removing a share deletes only its configuration/state; its directory and files remain.

## Users

Supported choices are an existing Linux user, a new normal Linux user, or a Samba-only Linux account with `/usr/sbin/nologin`. Safe mixed-case names such as `Windows-BMMQTT` are supported. If a normal account name is outside Debian `adduser`'s default lower-case policy, the manager uses `--allow-bad-names` only after its own strict validation; Linux and Samba keep the same spelling.

Samba-only accounts are created without a home directory. Linux still stores a prospective path such as `/home/Windows-BMMQTT`; the inventory displays `not created` when that directory intentionally does not exist. A missing home for a normal account is marked `[missing]`. The same-name group normally shown for each account is its primary Linux group, while `smbshare` is the additional workspace group.

Passwords are entered directly through `smbpasswd`. Existing accounts are selected from a numbered, color-coded list. The manager can change the Samba password, enable/disable the Samba account, add/remove membership through a guided share-group selection and delete only the Samba account while retaining the Linux account and files. A primary Linux group is never removed by this Samba operation.

## Access matrix and live activity

The read-only access matrix combines each effective share rule, its Linux group membership and the Samba account database. It lists enabled Samba users with group access and warns about disabled Samba accounts, Linux group members without a Samba account and Samba records without a matching Linux account. It explains configuration eligibility; it does not validate passwords or prove a network path.

The read-only live view runs `smbstatus` and displays current sessions, client addresses, connected shares and locked/open files. Empty service or lock sections mean that no matching live activity exists at that moment. The manager does not disconnect clients or modify files.

## Permissions, firewall and diagnostics

The permission check displays effective path, access restriction, force group and root directory owner/mode. For a managed share it can repair only the root group and mode to `2770`; contents are never recursively rewritten.

SMB normally uses TCP 445. Menu entry **13** provides a dedicated Samba firewall flow: TCP, port 445, the permanent lifetime and the rule description are pre-filled. It lists configured remote S2S networks, individual remote Debian S2S VTI addresses as `/32` hosts and the managed WireGuard client network. Sources already allowed are marked separately; a custom trusted IPv4/CIDR can also be entered. Complete tunnel transfer networks, Docker networks and public `any` access are deliberately not offered. Provider firewall rules remain separate.

Diagnostics check `smbd` active/enabled state, `testparm`, TCP 445, Samba user database, manager include and recent journal entries. Validate/reload never reloads an invalid configuration.
