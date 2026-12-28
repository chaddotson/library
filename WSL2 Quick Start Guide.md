# WSL2 Quick Start Guide

*Windows Subsystem for Linux — Setup, Commands, Filesystem Access & Best Practices*

A practical reference for Windows users, developers, system administrators, IT professionals, and anyone learning Linux. Examples assume Windows 11, WSL2, Ubuntu, and Bash. Replace `Ubuntu` and `username` with your actual distribution name and username where applicable.

> **Command conventions:** Commands marked PowerShell run on Windows; commands marked Bash run inside WSL. Do not run every example blindly, particularly commands that delete files or stop services.

## 1. What is WSL2?

Windows Subsystem for Linux 2 (WSL2) runs a real Linux kernel in a lightweight, managed virtual machine integrated with Windows. It does not require dual booting or manually managing a conventional VM.

WSL2 supports native Linux tools, Bash scripting, Windows/Linux filesystem interoperability, Docker and container development, Linux graphical applications (on supported systems), software development, SSH, and systemd services.

| Windows host | WSL2 Linux environment |
|---|---|
| File Explorer | Linux filesystem |
| PowerShell and Windows Terminal | Bash and Linux utilities |
| VS Code graphical interface | Linux development tools |
| Windows applications | Linux applications and services |

## 2. Installing WSL2

Open **PowerShell as Administrator**:

```powershell
wsl --install
```

Restart Windows if prompted. Launch Ubuntu and create a Linux username and password. These credentials are separate from your Windows credentials. Password characters are not displayed when typing in Linux.

Verify the installation from PowerShell:

```powershell
wsl --list --verbose
```

Example:

```text
  NAME       STATE      VERSION
* Ubuntu     Running    2
```

If an existing distribution uses WSL1, back up important files before converting it:

```powershell
wsl --set-version Ubuntu 2
```

Update WSL itself from PowerShell:

```powershell
wsl --update
```

Update Ubuntu from Bash:

```bash
sudo apt update && sudo apt upgrade
```

## 3. Essential WSL management commands

Run from PowerShell or Windows Command Prompt.

| Command | Description |
|---|---|
| `wsl` | Launch the default distribution |
| `wsl ~` | Launch WSL in the Linux home directory |
| `wsl -l -v` | List installed distributions and WSL versions |
| `wsl -l -o` | List available distributions |
| `wsl --version` | Display WSL component versions |
| `wsl --status` | Display WSL configuration |
| `wsl --update` | Update WSL |
| `wsl --shutdown` | Stop all running WSL distributions and the WSL2 VM |
| `wsl --terminate Ubuntu` | Stop Ubuntu |
| `wsl -d Ubuntu` | Launch Ubuntu |
| `wsl -u root` | Launch the default distribution as root |
| `wsl --set-default Ubuntu` | Set the default distribution |
| `wsl --set-default-version 2` | Use WSL2 for future installations |
| `wsl --help` | Display available commands |

Save work before terminating or shutting down WSL.

## 4. Understanding the filesystem

Windows and Linux have separate filesystems but can access each other's files.

```text
Windows                     Linux (WSL2)
C:\                         /
├── Users                   ├── home
│   └── username            │   └── username
│       ├── Desktop         │       └── projects
│       ├── Documents       ├── etc
│       └── Downloads       ├── var
├── Program Files           ├── tmp
└── Windows                 └── mnt
                                └── c (Windows C: drive)
```

- Windows accesses Linux through `\\wsl.localhost\` or `\\wsl$\`.
- Linux accesses Windows through `/mnt/c/` (with default automount settings).

| Linux directory | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `~` | Current user's home directory |
| `/home` | User home directories |
| `/root` | Root user's home directory |
| `/etc` | System configuration |
| `/var` | Logs and application data |
| `/tmp` | Temporary files |
| `/usr` | Installed programs and libraries |
| `/opt` | Optional software |
| `/bin` | Executable commands |
| `/mnt` | Mounted filesystems |
| `/mnt/c` | Windows C: drive |
| `/mnt/d` | Windows D: drive, if mounted |

Linux filenames are generally case-sensitive. For example, `File.txt` and `file.txt` can be different files.

## 5. Browse the Linux filesystem from Windows

Press **Win + E** to open File Explorer. Enter this path in the address bar:

```text
\\wsl.localhost\
```

Alternatively:

```text
\\wsl$\
```

Select your distribution. You may also see a **Linux** entry in the File Explorer navigation pane.

| Location | Windows File Explorer path |
|---|---|
| All distributions | `\\wsl.localhost\` |
| Ubuntu root | `\\wsl.localhost\Ubuntu\` |
| Home directories | `\\wsl.localhost\Ubuntu\home` |
| Personal home | `\\wsl.localhost\Ubuntu\home\username` |
| Configuration | `\\wsl.localhost\Ubuntu\etc` |
| System logs | `\\wsl.localhost\Ubuntu\var\log` |

You can create, copy, move, edit, and delete Linux files through these paths, subject to Linux permissions. Find your Linux username and home directory by running `whoami` and `echo "$HOME"` in Bash.

> **Important:** Do not directly manipulate the underlying WSL virtual disk or distribution storage files in Windows AppData. Use supported filesystem paths instead.

## 6. Create a desktop shortcut to your WSL home

1. Right-click the Windows desktop.
2. Select **New → Shortcut**.
3. Enter this shortcut location:

   ```text
   wsl.exe --cd ~ --exec explorer.exe .
   ```

4. Click **Next**.
5. Name the shortcut **WSL Home**.
6. Click **Finish**.

This opens the default WSL distribution's Linux home directory without hardcoding your username.

Other useful shortcut targets:

```text
wsl.exe -d Ubuntu --cd ~ --exec explorer.exe .
wsl.exe --cd / --exec explorer.exe .
wsl.exe --cd ~
```

These open a specific distribution's home, the Linux root filesystem, and a Linux terminal in your home directory, respectively.

You can also create a direct folder shortcut using `\\wsl.localhost\Ubuntu\home\username`. Navigate to that folder in Explorer, right-click it, and select **Pin to Quick access** for permanent access.

## 7. Open Windows File Explorer from Linux

Run from Bash:

| Command | Description |
|---|---|
| `explorer.exe .` | Open current directory |
| `(cd ~ && explorer.exe .)` | Open Linux home without changing the shell's directory |
| `(cd / && explorer.exe .)` | Open Linux root |
| `(cd /mnt/c && explorer.exe .)` | Open Windows C: drive |
| `explorer.exe "$(wslpath -w ..)"` | Open parent directory |

Example:

```bash
cd ~/projects
explorer.exe .
```

For arbitrary Linux paths, explicitly convert them to Windows paths:

```bash
explorer.exe "$(wslpath -w "$HOME")"
```

## 8. Access Windows files from Linux

Windows drives are normally mounted under `/mnt`.

```bash
cd /mnt/c
ls
```

Access your Windows Downloads directory:

```bash
cd /mnt/c/Users/username/Downloads
```

Copy Windows files to Linux and vice versa:

```bash
cp /mnt/c/Users/username/Downloads/file.txt ~/
cp ~/file.txt /mnt/c/Users/username/Desktop/
```

Use quotes around paths containing spaces. Replace `username` with your Windows username, which may differ from your Linux username. Windows Desktop and Documents may be redirected to OneDrive or another location.

Convert paths using `wslpath`:

```bash
# Linux path to Windows path
wslpath -w "$HOME"

# Windows path to Linux path
wslpath -u 'C:\Users\username\Documents'
```

## 9. Where should files be stored?

| Linux workloads | Windows workloads |
|---|---|
| `~/projects` | `/mnt/c/Users/username` |
| Git repositories, Docker projects, Python, Node.js, Bash scripts, compilers | Office documents, Windows-native development and applications |

Linux development projects generally perform better in the native Linux filesystem than under `/mnt/c`, particularly when accessing thousands of small files. Store files on the same operating system as the tools that primarily use them.

Never directly edit WSL's virtual disk or distribution storage in Windows AppData.

## 10. Essential Linux commands

### Navigation and file management

| Command | Description |
|---|---|
| `pwd` | Show current directory |
| `ls` | List files |
| `ls -la` | List all files, including hidden files |
| `ls -lh` | List files with readable sizes |
| `cd ~` | Go to home directory |
| `cd /` | Go to root directory |
| `cd ..` | Go up one directory |
| `cd -` | Return to previous directory |
| `mkdir folder` | Create a directory |
| `mkdir -p a/b/c` | Create nested directories |
| `touch file.txt` | Create an empty file or update its timestamp |
| `cp file.txt backup.txt` | Copy a file |
| `cp -r folder backup` | Copy a directory |
| `mv old.txt new.txt` | Move or rename a file |
| `rm file.txt` | Delete a file |
| `rm -ri folder` | Recursively delete with confirmation |
| `clear` | Clear the terminal |

> Linux `rm` normally deletes files permanently rather than moving them to the Windows Recycle Bin. Check paths before deleting anything.

### Viewing and editing files

| Command | Description |
|---|---|
| `cat file.txt` | Display file contents |
| `less file.txt` | Browse file contents (`q` to quit) |
| `head file.txt` | Show beginning of file |
| `tail file.txt` | Show end of file |
| `tail -f file.log` | Monitor a live log (Ctrl+C to stop) |
| `nano file.txt` | Edit a file |
| `grep "text" file.txt` | Search file contents |
| `find ~ -name "*.txt"` | Find text files in home |
| `history` | Display command history |
| `man ls` | Display command documentation |

### System information

| Command | Description |
|---|---|
| `whoami` | Current Linux username |
| `echo $HOME` | Current home directory |
| `hostname` | System hostname |
| `hostname -I` | Display IP addresses |
| `uname -a` | Kernel information |
| `cat /etc/os-release` | Distribution information |
| `df -h` | Filesystem disk usage |
| `du -sh *` | Size of visible files and folders |
| `free -h` | Memory usage |
| `top` | Running processes |
| `ps aux` | List processes |
| `uptime` | System uptime |
| `ip addr` | Network interfaces |
| `ss -tuln` | Listening network ports |

## 11. Linux permissions and elevated privileges

Inspect permissions:

```bash
ls -l
```

Example: `-rwxr-xr--` means a regular file with read/write/execute permissions for the owner, read/execute for the group, and read for others.

| Symbol | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute (or traverse a directory) |
| `-` | Permission not granted |

```bash
# Make a script executable
chmod +x script.sh

# Restrict a private file to its owner
chmod 600 private.txt

# Execute a command with elevated privileges
sudo apt update

# Temporarily switch to a root shell
sudo -i

# Return to your normal user
exit
```

Avoid unnecessary `sudo` use and unrestricted permissions such as `chmod 777`. Windows-mounted drives may have different permission behavior.

## 12. Installing software

Ubuntu and Debian use APT.

```bash
sudo apt update          # Refresh package information
sudo apt upgrade         # Upgrade installed packages
sudo apt install git     # Install a package
apt search python3       # Search packages
sudo apt remove git      # Remove a package
sudo apt autoremove      # Remove unnecessary dependencies (review first)
```

### Recommended starter utilities

```bash
sudo apt update
sudo apt install -y \
  git curl wget unzip zip jq nano vim tree htop rsync \
  build-essential openssh-client python3 python3-pip python3-venv
```

| Utility | Purpose |
|---|---|
| `git` | Version control |
| `curl`, `wget` | HTTP requests and downloads |
| `jq` | Process JSON data |
| `tree` | Visualize directory structures |
| `htop` | Interactive process monitoring |
| `rsync` | File synchronization |
| `nano`, `vim` | Terminal text editors |
| `openssh-client` | SSH connectivity |
| `build-essential` | Compilers and build tools |
| `python3` | Python programming |

For Python projects, prefer virtual environments instead of installing packages into the system Python:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install requests
deactivate
```

## 13. Windows and Linux command interoperability

### Run Windows commands from Linux

```bash
explorer.exe .
notepad.exe
ipconfig.exe
powershell.exe -Command "Get-Date"
echo "Hello from WSL" | clip.exe
powershell.exe -NoProfile -Command Get-Clipboard
```

### Run Linux commands from PowerShell

```powershell
wsl ls -la
wsl pwd
wsl whoami
wsl uname -a
wsl df -h
wsl hostname -I
wsl bash -c "pwd && ls -la"
```

This is useful for automation combining Windows and Linux utilities. Windows executable arguments are not automatically translated from Linux paths; use `wslpath` when needed.

## 14. Configure Windows Terminal

Windows Terminal supports WSL distributions, PowerShell, Command Prompt, tabs, and split panes.

| Default shortcut | Action |
|---|---|
| Ctrl+Shift+T | New tab |
| Ctrl+Shift+W | Close pane or tab |
| Ctrl+Shift+F | Search terminal |
| Ctrl+Shift+C | Copy |
| Ctrl+Shift+V | Paste |
| Alt+Shift+D | Duplicate pane |
| Ctrl+Shift+P | Command palette |
| Ctrl+, | Settings |

To set Ubuntu as the default profile, open Windows Terminal Settings → Startup → Default profile, choose Ubuntu, and save.

To start in the Linux home directory, configure the profile's starting directory or use this command line:

```text
wsl.exe -d Ubuntu --cd ~
```

## 15. Using Visual Studio Code with WSL

Install [VS Code](https://code.visualstudio.com/) on **Windows**, then install Microsoft's [WSL extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl).

Inside WSL:

```bash
mkdir -p ~/projects/demo
cd ~/projects/demo
code .
```

The Windows editor connects to a VS Code Server inside Linux. Project files, extensions that require the remote environment, Git, compilers, and terminal commands run in the appropriate Linux environment.

## 16. Configure Git

Inside WSL:

```bash
sudo apt install git
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.autocrlf input
git config --list
```

Clone a repository (replace the example URL):

```bash
mkdir -p ~/projects
cd ~/projects
git clone https://github.com/owner/repository.git
```

The `core.autocrlf input` setting converts CRLF to LF on input to Git. Repository `.gitattributes` settings may override it. Git configuration and credentials in WSL can be separate from those in Windows.

## 17. Customize your Linux environment

Edit your Bash configuration:

```bash
nano ~/.bashrc
```

Add useful aliases at the bottom:

```bash
alias ll='ls -alh'
alias la='ls -A'
alias cls='clear'
alias home='cd ~'
alias projects='cd ~/projects'
alias open='explorer.exe .'
alias winhome='cd /mnt/c/Users/username'
alias myip='hostname -I'
alias disk='df -h'
alias ports='ss -tuln'
alias update='sudo apt update && sudo apt upgrade'
```

Replace `username` with your Windows username. Apply changes:

```bash
source ~/.bashrc
```

Now `open` opens your current Linux directory in Windows File Explorer.

### Recommended home directory structure

```text
~/
├── projects/       Development projects
├── scripts/        Automation scripts
├── bin/            Personal executables
├── documents/      Linux documents
├── downloads/      Downloaded files
├── backups/        Temporary backups
├── .ssh/           SSH keys and configuration
├── .bashrc         Bash configuration
└── .gitconfig      Git configuration
```

Create the directories:

```bash
mkdir -p ~/{projects,scripts,bin,documents,downloads,backups}
```

Keep independent backups outside the distribution as well.

## 18. Networking and localhost

Applications running in WSL2 can normally be reached from Windows through `localhost`, depending on the networking configuration.

Test with a Python HTTP server:

```bash
mkdir -p ~/projects/web-test
cd ~/projects/web-test
echo "Hello from WSL2" > index.html
python3 -m http.server 8080 --bind 127.0.0.1
```

Open [http://localhost:8080](http://localhost:8080) in your Windows browser. Press Ctrl+C in the Linux terminal to stop the server.

Useful network diagnostics:

```bash
hostname -I
ip addr
ip route
ss -tuln
curl -I https://www.microsoft.com
ping -c 4 google.com
```

WSL2 supports NAT networking and, on supported Windows 11 systems, mirrored networking. Mirrored networking can improve VPN compatibility and Windows/Linux networking integration. Avoid exposing services to your local network unless necessary; check firewall settings.

## 19. Manage Linux services with systemd

Check whether systemd is running:

```bash
ps -p 1 -o comm=
```

If the output is `systemd`, standard service management commands are available:

```bash
systemctl list-units --type=service --state=running
systemctl status ssh
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
journalctl -u ssh
```

SSH examples assume the SSH server is installed and configured. Installing the SSH client alone does not install the server.

If systemd is not enabled, edit `/etc/wsl.conf`:

```bash
sudo nano /etc/wsl.conf
```

Add or merge into the existing configuration:

```ini
[boot]
systemd=true
```

From PowerShell, save work and restart WSL:

```powershell
wsl --shutdown
wsl ~
```

Recent Ubuntu installations may already enable systemd. Services do not guarantee that WSL will remain running indefinitely.

## 20. Configure WSL2 memory and CPU resources

Global WSL2 resource configuration is stored in the Windows file `%USERPROFILE%\.wslconfig`.

Open from PowerShell:

```powershell
notepad "$env:USERPROFILE\.wslconfig"
```

Example for a machine with 16 GB RAM and 8 logical processors:

```ini
[wsl2]
memory=8GB
processors=4
swap=4GB
localhostForwarding=true
```

These are optional resource limits, not permanently reserved resources. They are examples, not universal recommendations. WSL's default resource management may be sufficient. Adjust according to the Windows host and workload; merge settings into an existing configuration rather than blindly overwriting it.

Apply changes after saving work:

```powershell
wsl --shutdown
```

| Configuration | Scope |
|---|---|
| `%USERPROFILE%\.wslconfig` | Global WSL2 VM settings |
| `/etc/wsl.conf` | Individual Linux distribution |
| `~/.bashrc` | Individual user's Bash environment |
| `~/.profile` | User login environment |
| `/etc/fstab` | Filesystem mounts |

## 21. Backup and restore WSL2

Export a distribution to back up its Linux files, packages, and configuration. Run from PowerShell:

```powershell
New-Item -ItemType Directory -Force C:\WSL-Backups
wsl --shutdown
wsl --export Ubuntu C:\WSL-Backups\Ubuntu.tar
```

Save work before shutdown. Keep the export on a separate disk or other protected backup location. It may contain private keys and credentials.

Restore the export under a new name:

```powershell
New-Item -ItemType Directory -Force C:\WSL\Ubuntu-Restored
wsl --import Ubuntu-Restored C:\WSL\Ubuntu-Restored C:\WSL-Backups\Ubuntu.tar --version 2
wsl -d Ubuntu-Restored
```

Imported distributions may initially use root. Configure the default user by adding or merging the following in `/etc/wsl.conf` inside the restored distribution:

```ini
[user]
default=username
```

Replace `username` with an existing Linux user. Terminate and relaunch the restored distribution to apply changes.

### Delete a distribution (destructive)

```powershell
wsl --unregister Ubuntu
```

**WARNING:** Unregistering a distribution permanently deletes its Linux filesystem, installed applications, configuration, and user data. Verify your backup and restoration before doing this. WSL exports do not include files on mounted Windows drives; back those up separately.

## 22. Troubleshooting

| Problem | Possible solution |
|---|---|
| WSL will not start | Save work, run `wsl --shutdown`, then relaunch |
| WSL is outdated | Run `wsl --update` |
| Distribution is missing | Run `wsl -l -v` |
| Linux files are missing in Explorer | Try `\\wsl$\` or launch the distribution |
| Package installation fails | Run `sudo apt update` and review the error |
| Permission denied | Check ownership and permissions with `ls -l` |
| Linux disk is full | Run `df -h` and `du -sh *` |
| High memory usage | Run `free -h` and `htop` |
| Slow Git or builds | Move Linux projects from `/mnt/c` to `~/projects` |
| Script will not execute | Check the shebang and run `chmod +x script.sh` if appropriate |
| Script has Windows line endings | Convert the file to LF line endings |
| Service will not start | Check `systemctl status` and `journalctl` |
| VS Code cannot connect | Verify the WSL extension is installed |
| Network port unavailable | Check `ss -tuln`, service bindings, and firewall settings |

### Reset a stuck WSL environment

From PowerShell:

```powershell
wsl --shutdown
wsl --update
wsl ~
```

Save your work before shutting down WSL; running processes will stop.

### Reset a forgotten Linux password

From PowerShell:

```powershell
wsl -d Ubuntu -u root
```

Inside Linux:

```bash
passwd username
exit
```

Replace `username` with your actual Linux username.

## 23. WSL2 best practices

- Store Linux development projects in the Linux filesystem.
- Access Linux files through `\\wsl.localhost\` or `\\wsl$\`.
- Use Windows Terminal and the VS Code WSL extension.
- Keep WSL and Linux packages updated.
- Regularly export important distributions and maintain separate backups.
- Use a normal Linux user; elevate privileges only when needed.
- Use LF line endings for Linux scripts.
- Keep scripts and suitable configuration files under version control.
- Protect SSH private keys, passwords, and credentials; never commit secrets to Git.
- Avoid exposing network services unnecessarily.
- Remember that WSL2 is integrated with Windows, not a fully isolated security sandbox.

## 24. Quick reference cheat sheet

### Windows / PowerShell

| Command | Purpose |
|---|---|
| `wsl ~` | Open Linux home in a terminal |
| `wsl -l -v` | List distributions |
| `wsl --status` | WSL status |
| `wsl --update` | Update WSL |
| `wsl --shutdown` | Stop WSL |
| `wsl -d Ubuntu` | Launch Ubuntu |
| `wsl.exe --cd ~ --exec explorer.exe .` | Open Linux home in File Explorer |

### Linux / Bash

| Command | Purpose |
|---|---|
| `cd ~` | Go home |
| `ls -la` | List all files |
| `pwd` | Current directory |
| `explorer.exe .` | Open File Explorer |
| `code .` | Open VS Code (requires WSL extension) |
| `sudo apt update` | Refresh packages |
| `sudo apt upgrade` | Upgrade packages |
| `df -h` | Disk usage |
| `free -h` | Memory usage |
| `hostname -I` | IP addresses |
| `cd /mnt/c` | Go to Windows C: drive |

### Windows File Explorer paths

```text
\\wsl.localhost\
\\wsl$\
\\wsl.localhost\Ubuntu\home
\\wsl.localhost\Ubuntu\home\username
```

## 25. New user setup checklist

- [ ] Install WSL2 and Ubuntu.
- [ ] Create Linux username and password.
- [ ] Verify distribution is running WSL2.
- [ ] Update WSL.
- [ ] Update Linux packages.
- [ ] Install essential Linux utilities.
- [ ] Configure Windows Terminal.
- [ ] Create WSL home desktop shortcut.
- [ ] Pin Linux home to Quick Access.
- [ ] Create projects and scripts directories.
- [ ] Install VS Code and WSL extension.
- [ ] Configure Git.
- [ ] Configure Bash aliases.
- [ ] Test Windows and Linux filesystem access.
- [ ] Test localhost networking.
- [ ] Create and verify an initial distribution backup.

## 26. Official documentation

| Resource | Link |
|---|---|
| WSL documentation | [Microsoft Learn](https://learn.microsoft.com/en-us/windows/wsl/) |
| Installation | [Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install) |
| Command reference | [Basic WSL commands](https://learn.microsoft.com/en-us/windows/wsl/basic-commands) |
| Development environment | [WSL environment setup](https://learn.microsoft.com/en-us/windows/wsl/setup/environment) |
| Filesystem integration | [Working across filesystems](https://learn.microsoft.com/en-us/windows/wsl/filesystems) |
| Advanced configuration | [WSL configuration](https://learn.microsoft.com/en-us/windows/wsl/wsl-config) |
| Networking | [WSL networking](https://learn.microsoft.com/en-us/windows/wsl/networking) |
| Troubleshooting | [WSL troubleshooting](https://learn.microsoft.com/en-us/windows/wsl/troubleshooting) |
| VS Code | [Developing in WSL](https://code.visualstudio.com/docs/remote/wsl) |
| Source code and issues | [Microsoft WSL GitHub](https://github.com/microsoft/WSL) |

---

*Guide assumptions: Windows 11, a current WSL2 installation, Ubuntu, and Bash. Most sections also apply to supported Windows 10 systems and other distributions, although package management and feature availability differ. Commands are examples and have not been executed on your particular Windows system.*
