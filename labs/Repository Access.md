# Lab 02: Manual Repository File Setup

## Objective
Manually create DNF repository configuration files for BaseOS and AppStream on a Red Hat Enterprise Linux system.

## Environment
- OS: Red Hat Enterprise Linux 9
- Tool: Vim
- Package Manager: DNF
- Configuration Directory: `/etc/yum.repos.d/`

## Requirements
Create two repository configuration files:

- `baseos.repo`
- `appstream.repo`

Both repositories must be enabled and accessible.

## Step 1: Create the BaseOS Repository File

Open a new repository file:

```bash
vim /etc/yum.repos.d/baseos.repo
```

Add the following configuration:

```ini
[baseos]
name=BaseOS
baseurl=https://repo.example.com/rhel9_10/BaseOS
enabled=1
gpgcheck=0
```

Save the file and exit Vim.

## Step 2: Create the AppStream Repository File

Open another repository file:

```bash
vim /etc/yum.repos.d/appstream.repo
```

Add the following configuration:

```ini
[appstream]
name=AppStream
baseurl=https://repo.example.com/rhel9_10/AppStream
enabled=1
gpgcheck=0
```

Save the file and exit Vim.

## Step 3: Verify Repository Availability

Run:

```bash
dnf repolist
```

Both repositories should appear in the output:

- BaseOS
- AppStream

Ensure both repositories are enabled and accessible.

## Verification Checklist

- [ ] BaseOS repository file created.
- [ ] AppStream repository file created.
- [ ] Correct repository URLs configured.
- [ ] Both repositories enabled.
- [ ] `dnf repolist` displays both repositories.
- [ ] Both repositories are accessible.

## Skills Practised
- Manual DNF repository configuration.
- Creating `.repo` files.
- Using Vim to edit configuration files.
- Understanding repository IDs and BaseURLs.
- Verifying repositories using DNF.

## Notes
The repository URLs provided in this exercise use `repo.example.com`. Use the actual repository URLs supplied by your training environment if these are placeholders.
