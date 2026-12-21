# Day 5 – File Permissions, Ownership and Security Auditing

## Objective
Identify insecure files under `/home`, correct their permissions and ownership, review ACL entries, and configure a secure default umask when required.

## Task 1 – Find Insecure Files Under /home
- Find files writable by everyone.
- Find files readable by everyone where inappropriate.
- Find files and directories with permissions 777.
- Find files and directories writable by their group.
- Identify home directories that allow access to other users.
- Record insecure file paths and current permissions.

## Task 2 – Correct File Permissions
- Set confidential files accessible only by their owners.
- Assign appropriate read permissions to normal text files.
- Ensure private directories are not accessible to other users.
- Remove unnecessary write permissions from group and others.
- Verify permission changes.

## Task 3 – Ownership and Group Ownership
- Identify files belonging to the wrong user or group.
- Check file ownership.
- Correct ownership where necessary.
- Correct group ownership where necessary.
- Verify the results.

## Task 4 – Review ACL Permissions
- Display ACL entries for suspicious files.
- Identify additional user and group permissions.
- Remove unnecessary ACL entries only after confirming they are not required.
- Verify final ACL entries.

## Task 5 – Check and Configure Default umask
- Display the current umask.
- Explain how umask affects newly created files and directories.
- Decide whether the current setting is appropriate.
- Update the system-wide default umask in `/etc/profile` if required.
- Verify the setting using a new login shell.

## Task 6 – Final Security Audit Report
Prepare a report containing:
- Insecure files found.
- Original and corrected permissions.
- Original and corrected ownership.
- ACL changes.
- Original and final umask.
- Verification results.

## Tools Used
- ls
- find
- chmod
- chown
- chgrp
- getfacl
- setfacl
- umask

## Learning Outcomes
- Understand Linux file permissions.
- Manage file and directory ownership.
- Inspect and manage ACL permissions.
- Understand default umask settings.
- Perform basic Linux security auditing.
