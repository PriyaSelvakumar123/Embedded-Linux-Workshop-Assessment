# Embedded Linux Workshop

Five days of practical work in Linux system administration on Ubuntu.

**Author:** Priya Dharshini S, B.E. Electronics and Communication Engineering, Bannari Amman Institute of Technology

The combined report is in [Embedded_Linux_Workshop_Report.docx](Embedded_Linux_Workshop_Report.docx).

## Contents

| Day | Topic | Summary |
|---|---|---|
| 1 | [User and Group Management](Day-1_User-Group-Management/) | Bash automation for 10 department groups and 100 users, with random passwords and forced change at first login |
| 2 | [APT Package Management](Day-2_APT-Package-Management/) | Status, metadata, repository policy, file listing, ownership and removal of the tree package |
| 3 | [Service Management](Day-3_Service-Management/) | Review of user and system services and network listeners; CUPS service disabled |
| 4 | [Process Management](Day-4_Process-Management/) | Method for investigating CPU and memory usage (results not recorded) |
| 5 | [File Permissions and Security](Day-5_File-Permissions-Security/) | Method for auditing permissions, ownership, access control lists and default settings (results not recorded) |

## Repository Structure

Each day has its own folder with a `README.md`. Day 1 also includes the Bash scripts. Days 1 to 3 include screenshots under `output/screenshots/`, and Day 3 includes `output/final_verification.txt`.

## Day-wise Details

### Day 1: User and Group Management
- Created 10 department groups and 100 user accounts, each with a home directory and Bash shell.
- Generated a unique password for every user.
- Forced a password change at first login and set ageing (minimum 1 day, maximum 90, warning 7).
- Ran the user creation script again: 0 created, 100 skipped, 0 failures.

### Day 2: APT Package Management
- Checked that the tree package (2.3.1-1) was installed and up to date.
- Viewed its details, repository policy, files and ownership.
- Removed the package and verified the removal.

### Day 3: Service Management
- Enabled the PipeWire audio user services.
- Reviewed system services and listening ports.
- Disabled and stopped the CUPS printing service, and kept the cron scheduler. The CUPS socket and path units were still active and can start it again.

### Day 4: Process Management
Covers finding high CPU and memory processes, understanding kernel threads, and stopping or deprioritising processes safely.

### Day 5: File Permissions and Security
Covers finding world-writable files, correcting permissions and ownership, reviewing access control lists and setting default permissions.

## Learning Outcomes
- Automate account administration with Bash.
- Manage packages and services on Ubuntu.
- Investigate processes and network listeners.
- Apply secure file permissions and password policies.

## Safety Notes
- Practise on a virtual machine or test system.
- Back up system files before changing them.
- Check what a service or process does before stopping it.
- Never commit passwords or credential files.
