# Day 1 – Linux User and Group Management

## 1. Objective

To automate Linux user and group administration using Bash shell scripts. This practical covers group creation, user account creation, password management, password ageing and account verification.

## 2. Environment

- Operating System: Ubuntu Linux
- Shell: Bash
- Password Generation: OpenSSL
- User Management Utilities: useradd, groupadd, id
- Password Management Utilities: passwd, chpasswd, chage

## 3. Tasks Performed

### Task 1: Environment Verification
Verified the Linux environment and availability of required commands.

### Task 2: Account File Backup
Created a protected backup directory and backed up:
- /etc/passwd
- /etc/group
- /etc/shadow
- /etc/gshadow

### Task 3: Department Group Creation
Created 10 department groups:

1. developers
2. testers
3. devops
4. support
5. hr
6. finance
7. sales
8. marketing
9. designers
10. analysts

### Task 4: User Account Creation
Created 10 users for each department, resulting in 100 user accounts.

Each account was configured with:
- Unique UID
- Correct primary group
- Dedicated home directory
- Bash login shell

### Task 5: Automation Using Bash

Created `user_management.sh` to automate user account creation.

The script checks whether users and groups already exist, validates existing account configurations, and reports creation failures.

### Task 6: Password Management

Created `password_management.sh` to:
- Generate random passwords using OpenSSL.
- Assign passwords using chpasswd.
- Force password changes at first login.
- Store initial credentials in a protected root-only file.
- Avoid resetting existing passwords during repeated execution.

### Task 7: Password Ageing

Configured password policies using `chage`:

| Policy | Configuration |
|---|---|
| Minimum password age | 1 day |
| Maximum password age | 90 days |
| Warning period | 7 days |
| First-login password change | Enabled |

### Task 8: Account Verification

Verified all 100 user accounts for:
- Account existence
- Unique UIDs
- Correct primary groups
- Home directory availability
- Bash shell configuration
- Password ageing

### Task 9: Idempotency Testing

Executed the user management script again.

The script correctly identified and skipped all 100 existing accounts without creating duplicates.

## 4. Final Verification Results

| Verification | Result |
|---|---:|
| Department groups | 10/10 |
| User accounts | 100/100 |
| Unique UIDs | 100/100 |
| Correct primary groups | 100/100 |
| Valid home directories | 100/100 |
| Bash shells | 100/100 |
| Passwords configured | 100/100 |
| Password ageing | 100/100 |
| Idempotency test | PASS |

## 5. Files in This Directory

| File | Description |
|---|---|
| `user_management.sh` | Automates user and group validation and account creation |
| `password_management.sh` | Generates and configures initial passwords |
| `commands.txt` | Records Linux commands used during the practical |
| `output/` | Directory for practical execution outputs |

## 6. Security Considerations

- Account configuration files were backed up in a root-protected directory.
- Initial credentials were stored outside the GitHub repository.
- Credential storage permissions were restricted to root (600).
- The credential directory was restricted to root (700).
- Passwords were not printed during script execution.

## 7. Learning Outcomes

- Learned Linux user and group administration.
- Practised Bash scripting and automation.
- Understood password generation and account ageing.
- Applied Linux file permissions for credential protection.
- Learned idempotent script design.
- Verified Linux account configurations using system utilities.

## 8. Conclusion

Successfully completed the Linux User and Group Management practical by creating and validating 10 department groups and 100 user accounts. Automated account and password management using Bash scripts and verified password ageing and idempotent execution.
