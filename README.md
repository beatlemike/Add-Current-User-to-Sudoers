<img src="Add%20User%20to%20Sudoers%20Icon.png" alt="Add User to Sudoers" width="128">

# Add Current User to Sudoers
![language][language-zshell-shield]

macOS script that adds the currently logged-in console user to sudoers via a dedicated file in `/etc/sudoers.d`.

⚠️ **Intended for desktop support use only. Incorrect sudoers configuration can break administrative access.**

---

## Script Overview

| Script | Detect Console User | Uses sudoers.d | Prevents Duplicates | Password Required | Permissions Set |
|------|----------------------|---------------|---------------------|-------------------|-----------------|
| Add Current User to Sudoers | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## Table of Contents

- [What It Does](#what-it-does)
- [How It Works](#how-it-works)
- [Usage](#usage)
- [Notes for Developers](#notes-for-developers)

---

## What It Does

- Determines the currently logged-in console user
- Checks whether the user already has sudo privileges
- Adds the user to sudoers using `/etc/sudoers.d`
- Applies secure permissions (`440`)

---

## How It Works

1. **Identify Console User**
   - Uses:
     ```
     stat -f%Su /dev/console
     ```

2. **Preflight Check**
   - Searches `/etc/sudoers` to prevent duplicate entries

3. **Write Sudo Rule**
   - Creates:
     ```
     /etc/sudoers.d/<username>
     ```
   - Rule format:
     ```
     <username> ALL=(ALL) ALL
     ```

4. **Set Permissions**
   - Applies:
     ```
     chmod 440 /etc/sudoers.d/<username>
     ```

5. **Exit Cleanly**
   - Nothing happens if user already has sudo
   - Logs confirmation on success

---

## Usage

Intended to be run via Jamf Software Center:

- Requires an active logged-in user

---

## Notes for Developers

- This script is simple and has no logic to protect from running outside of the desktop ui

<!-- LINKS AND IMAGES -->
[language-zshell-shield]: https://img.shields.io/badge/language-zshell-green