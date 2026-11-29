# Linux system monitoring and administration

## Monitor the system

| Command | What it does |
| --- | --- |
| `uptime` | Show how long the system has been running and its load averages. |
| `top` | Watch processes and CPU and memory usage live. Press `q` to quit. |
| `ps -ef` | Show a snapshot of running processes and their IDs. |
| `free -h` | Show RAM and swap usage in readable units. |
| `df -h` | Show used and available space on mounted filesystems. |
| `du -sh projects` | Show the total disk usage of a directory. |
| `who` | Show who is logged in. |

[procps documentation](https://gitlab.com/procps-ng/procps) · [GNU Coreutils manuals](https://manpages.debian.org/stable/coreutils/)

## Run commands as an administrator and manage packages

The `apt` commands apply to Debian, Ubuntu, and other APT-based distributions.

| Command | What it does |
| --- | --- |
| `sudo -l` | List the commands your account may run with `sudo`. |
| `sudo command` | Run a command as root if your account is allowed to do so. Replace `command` with the command you want to run. |
| `sudo apt update` | Refresh the list of available packages and versions. |
| `sudo apt install tree` | Install the `tree` package. |
| `sudo apt upgrade` | Upgrade installed packages. Run `sudo apt update` first. |
| `sudo apt remove tree` | Uninstall the `tree` package. |

[`sudo` manual](https://manpages.debian.org/stable/sudo/sudo.8.en.html) · [Ubuntu Server APT guide](https://ubuntu.com/server/docs/how-to/software/package-management/)

## Services and logs on systemd

Replace `service-name` with the name of the service you want to manage.

| Command | What it does |
| --- | --- |
| `systemctl --failed` | List systemd units that have failed. |
| `systemctl status service-name` | Check the status of a service. |
| `sudo systemctl restart service-name` | Restart a service. |
| `sudo journalctl -u service-name -n 50` | Show the last 50 log entries for a service. |
| `sudo journalctl -u service-name -f` | Follow a service's logs live. Press Ctrl+C to stop. |

[`systemctl` manual](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html) · [`journalctl` manual](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)

## End a session, shut down, or reboot

| Command | What it does |
| --- | --- |
| `exit` | Close the current shell or SSH session. |
| `sudo shutdown -h now` | Power off the machine immediately. |
| `sudo shutdown -h +10` | Schedule a shutdown in 10 minutes. |
| `sudo shutdown -c` | Cancel a scheduled shutdown. |
| `sudo reboot` | Restart the machine. |

[`shutdown` manual](https://www.freedesktop.org/software/systemd/man/latest/shutdown.html) · [Back to contents](../README.md)
