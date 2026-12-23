# onepage: Linux, Git & GitHub DevOps Mini Project

A static one-page portfolio website hosted on a self-managed AWS EC2 instance, with a pull-request-based change workflow and a cron-based pull deployment mechanism.

> The website itself is a pre-built static template. The focus of this project is the infrastructure, the Linux administration and the Git workflow around it.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Technologies & Tools](#technologies--tools)
4. [Infrastructure Setup](#infrastructure-setup)
5. [Linux System Administration](#linux-system-administration)
6. [Network Configuration](#network-configuration)
7. [Storage & Web Server](#storage--web-server)
8. [Git & GitHub Workflow](#git--github-workflow)
9. [Automated Deployment](#automated-deployment)
10. [System Administration & Log Analysis](#system-administration--log-analysis)
11. [Testing & Validation](#testing--validation)
12. [Key Learnings](#key-learnings)
13. [Limitations](#limitations)
14. [Project Status](#project-status)

## Project Overview

The goal was to build a small end-to-end delivery chain by hand:

- Provision and configure a Linux server on AWS.
- Serve a static website with Apache HTTP Server from a dedicated EBS volume.
- Protect the `main` branch so that changes require a reviewed pull request.
- Deploy merged changes to the server automatically, using a scheduled pull.
- Practice day-to-day system administration tasks such as access log analysis and shell scripting.

This project was built as an exercise in the Aytitech DevOps Bootcamp. The website is a pre-built template provided for the exercise. The server setup, configuration, deployment script and Git workflow were implemented by me.

## Architecture

```mermaid
flowchart LR
    DEV["Developer<br/>(local machine)"] -- "push feature branch" --> GH[("GitHub<br/>onepage repo")]
    GH -- "Pull Request<br/>+ 1 approval" --> MAIN["main branch<br/>(protected)"]

    subgraph EC2["AWS EC2 (Amazon Linux 2023)"]
        CRON["cron<br/>every 10 min"] --> SCRIPT["deploy script"]
        SCRIPT -- "git clone / git pull<br/>into /tmp/onepage" --> TMP["/tmp/onepage"]
        TMP -- "cp -r -f" --> WWW["/var/www/html<br/>(XFS on EBS)"]
        WWW --> HTTPD["Apache httpd :80"]
    end

    MAIN -. "pulled by script" .-> SCRIPT
    USER["Browser"] -- "HTTP :80" --> HTTPD
```

The deployment is **pull-based and time-driven**: the server polls GitHub on a fixed schedule. GitHub does not notify the server, and there is no CI pipeline or webhook involved.

## Technologies & Tools

| Area | Tools |
|---|---|
| Cloud | AWS EC2, EBS, Elastic Network Interface (ENI), Security Groups |
| OS | Amazon Linux 2023, systemd, DNF |
| Web server | Apache HTTP Server (`httpd`) |
| Storage | `fdisk`, XFS, systemd mount unit |
| Version control | Git, GitHub (branch protection, pull requests) |
| Scheduling | cron |
| Scripting & text processing | Bash, `cut`, `sort`, `uniq`, `grep` |

## Infrastructure Setup

| Item | Configuration |
|---|---|
| AMI | Amazon Linux 2023 |
| Instance type | `t2.micro` |
| Authentication | SSH key pair |
| Inbound rules | SSH (22), HTTP (80) |
| Packages | System updated with `dnf`, Git installed |

Notes:

- AL2023 locks each AMI to a specific repository version. New package updates may not be visible until checking a newer repository version, for example with dnf --releasever=latest check-update.
- A security group is attached to a network interface (ENI), not to the instance itself. Rules for HTTP must be on the ENI that carries the public IP.

## Linux System Administration

- Created a new user and granted it sudo access by adding it to the `wheel` group.
- Created the `/evim` directory, set the new user and its primary group as owner and group (`chown`, `chgrp`), and changed the user's home directory to `/evim` with `usermod -d`.

## Network Configuration

- Created a second ENI in the AWS console and attached it to the instance (appears as `enX1`).
- Assigned `10.10.10.10/24` to `enX1` with `ip addr add`.
- Added a static route so that traffic to `199.199.199.0/24` leaves through `enX1`.

```text
10.10.10.10/24   -> address of this host (the network is 10.10.10.0/24)
```

Important details:

- `10.10.10.10` exists only in the operating system. It is not part of the VPC CIDR (the VPC uses `172.31.0.0/16`), so AWS does not route traffic to it.
- Addresses added with `ip addr add` and `ip route add` are not persistent across a reboot.

## Storage & Web Server

**Apache:** `httpd` was installed and enabled with `systemctl enable` so that it starts on boot.

**Dedicated disk for the document root:**

1. Created a 4 GB EBS volume and attached it to the instance (`/dev/xvdf`).
2. Created a single partition spanning the whole disk with `fdisk`.
3. Formatted the partition with XFS (`mkfs -t xfs /dev/xvdf1`).
4. Mounted it on `/var/www/html` using a systemd mount unit that references the filesystem by UUID.

```ini
# /etc/systemd/system/var-www-html.mount
[Unit]
Description=DataDisk

[Mount]
What=/dev/disk/by-uuid/<UUID>
Where=/var/www/html
Type=xfs
Options=defaults

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now var-www-html.mount
```

Notes:

- The unit file name must match the mount path (`/var/www/html` becomes `var-www-html.mount`).
- Mounting over a non-empty directory hides its previous contents.
- Apache was stopped while the mount was set up and restarted afterwards.

## Git & GitHub Workflow

The site was initialized as a Git repository and pushed to a public GitHub repository (`onepage`).

**Branch protection on `main`** (classic branch protection rule):

| Setting | Value |
|---|---|
| Require a pull request before merging | Enabled |
| Require approvals | 1 |
| Do not allow bypassing the above settings | Enabled |

Behavior:

- Direct pushes to `main` are rejected (`GH006: Protected branch update failed ... Changes must be made through a pull request`).
- The merge button stays blocked ("Review required") until another user approves the PR. GitHub does not let the author approve their own pull request, so a second collaborator is needed.
- Before "Do not allow bypassing" was enabled, the repository owner could still push directly to `main`, and GitHub reported the violation as bypassed. Enabling this option prevents administrators and other users with bypass permissions from bypassing the branch protection rules.

**Change workflow:**

```text
git switch main && git pull
git switch -c <feature-branch>
# edit, git add, git commit
git push -u origin <feature-branch>
# open a Pull Request on GitHub -> review/approval -> merge
```

`main` is never committed to directly.

## Automated Deployment

A Bash script on the server is run by cron every 10 minutes:

```cron
*/10 * * * * /home/ec2-user/script.sh
```

Script logic:

1. If `/tmp/onepage` exists, reset it to the last fetched state and pull the latest changes from `origin/main`.
2. If it does not exist, clone the repository into `/tmp`. This covers the first run and reboots, because `/tmp` is cleared on restart.
3. Replace the `ISIM` and `EPOSTA` placeholders in `index.html` with my name and e-mail address using `sed -i`.
4. Copy all files into `/var/www/html`, overwriting files with the same name.

```bash
if [ -d /tmp/onepage ]; then
    cd /tmp/onepage && git reset --hard origin/main && git pull
else
    git clone <repository-url> /tmp/onepage && cd /tmp/onepage
fi
sed -i 's/ISIM/<name>/g; s/EPOSTA/<email>/g' index.html
sudo cp -r -f ./* /var/www/html/
```

The placeholders stay in the repository and are substituted only in the deployed copy, so the Git history never contains personal data.

Combined with the protected `main` branch, a change reaches the server in at most about 10 minutes after its pull request is merged.

This is a scheduled **pull** mechanism implemented with cron. It is not a push-based CI/CD pipeline.

## System Administration & Log Analysis

Apache access logs are in `/var/log/httpd/access_log` and are readable only by root, so these commands need `sudo`.

**Unique client IPs, sorted numerically:**

```bash
sudo cut -d ' ' -f1 /var/log/httpd/access_log | sort -V | uniq > /tmp/unique_ips.txt
```

**Shell scripts written:**

| Script | Purpose |
|---|---|
| Largest of three numbers | Takes three arguments and prints the largest. Validates the argument count with `$#`. |
| IP lookup | Takes an IP address and reports whether it appears in the access log and how many times. Uses `cut` and `grep -cx` for exact matching. |

```bash
#!/bin/bash

if [ $# -ne 1 ]; then
    echo "Usage: $0 ip_address"
    exit 1
fi

ip="$1"
log="/var/log/httpd/access_log"

count=$(cut -d ' ' -f1 "$log" | grep -cx "$ip")

if [ "$count" -eq 0 ]; then
    echo "$ip not found"
else
    echo "$ip appears $count time(s) in the access log"
fi
```

## Testing & Validation

| Check | Result |
|---|---|
| `curl` to the instance's private IP | Apache default page returned |
| Access from a browser | Works over `http://`. Failed at first because the browser opened `https://`, and Apache only listens on port 80 |
| Direct push to `main` (bypass enabled) | Accepted, reported as bypassed rule violation |
| Direct push to `main` (bypass disabled) | Rejected with `GH006` |
| Pull request against protected `main` | Shows "Review required / Merging is blocked" |
| Change merged through a PR | Site updated on the server within about 10 minutes |
| Log analysis list | Unique IPs listed in order, including internet scanner traffic |

## Key Learnings

- AL2023 repository versioning and the role of `--releasever`.
- `dnf update` and `dnf upgrade` behave the same on Amazon Linux. This differs from `apt update` and `apt upgrade`.
- Security groups attach to ENIs. An ENI is the virtual network card of an instance.
- Writing IPs as `10.10.10.10/24` assigns a host address, while `10.10.10.0/24` names the network.
- systemd unit types (`.service`, `.mount`, `.timer`, ...) and the rule that mount unit names derive from the path.
- `sort` compares text. IP addresses need `sort -V` for numeric ordering.
- `grep` matches substrings. Exact matches need `-x`.
- Shell details: no spaces around `=` in assignments, `$` is needed to read variables, `sudo` does not apply to a redirection.
- Untracked files travel with you when you switch branches. Only commits belong to a branch.
- Branch protection does not apply to administrators unless bypassing is disabled.
- `git reset` moves the branch pointer. Commits that exist on another branch are not lost.

## Limitations

- **Polling delay:** deployments can lag by up to 10 minutes. There is no immediate trigger.
- **No automated tests or rollback:** the script deploys whatever is on `main`. A bad merge is deployed too.
- **Server-side deployment script:** it runs as a normal user with `sudo cp`, with no locking or error handling.
- **HTTP only:** no TLS certificate is configured.
- **Single instance:** no redundancy, load balancing or monitoring.
- **Non-persistent network changes:** the extra IP and route were added at runtime only.
- **Secondary address:** `10.10.10.10` is not routable inside the VPC.
- **Review requirement:** the 1-approval rule needs a second GitHub user. The repository owner cannot approve their own PRs.
- **Reboot behavior:** persistence of the mount unit and deployment after a full reboot is expected by design but was not separately tested.

## Project Status

**Completed** as a learning project. The scope covers Linux administration on AWS, Apache, systemd, Git/GitHub workflow with branch protection, and cron-based deployment. Containers, infrastructure as code and hosted CI/CD are outside this project's scope.
