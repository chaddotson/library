# VS Code with WSL — Setup Guide

VS Code runs on Windows and connects to a small server inside WSL. Your code, terminal, interpreters, and language extensions all live and run on the Linux side.

> Throughout this guide, `<distro>` means your WSL Linux distribution (e.g. `Ubuntu`, `Debian`, `openSUSE`). Run `wsl -l -v` in PowerShell to see yours.

---

## 1. Install WSL

In PowerShell **as Administrator**:

```powershell
wsl --install
```

This installs Ubuntu by default. To pick a different distro:

```powershell
wsl --list --online          # see available distros
wsl --install -d <distro>
```

Reboot, then create your Linux username and password when prompted.

## 2. Install VS Code on Windows

- Download from <https://code.visualstudio.com> and install it **on Windows** (not inside WSL). Keep **"Add to PATH"** checked.
- In VS Code, open Extensions (`Ctrl+Shift+X`) and install **WSL** by Microsoft (`ms-vscode-remote.remote-wsl`).

## 3. Install base tools in WSL

In your WSL terminal (Ubuntu/Debian shown):

```bash
sudo apt update
sudo apt install git build-essential
```

## 4. Keep your code in the Linux filesystem

```bash
mkdir -p ~/projects/myapp
cd ~/projects/myapp
```

Keep projects under `~/` (e.g. `/home/<you>/projects`), **not** under `/mnt/c/...`. Cross-filesystem access is much slower, breaks file watching, and triggers Git "unsafe repository" warnings.

## 5. Open the project in WSL

From the project folder in the WSL terminal:

```bash
code .
```

The first time, this installs the VS Code Server inside WSL. When connected, the **bottom-left corner** of VS Code shows **`WSL: <distro>`**.

Alternatives:
- Click the `><` button in the bottom-left → **Connect to WSL**, then File → Open Folder.
- File → Open Recent → entries tagged `[WSL: <distro>]` reopen directly in WSL.

## 6. Extensions are installed per side

Extensions installed on Windows don't automatically run in WSL. With a WSL window open, the Extensions panel shows a **"WSL: <distro> – Installed"** section. Language extensions must be installed there using **Install in WSL: <distro>**. UI-only extensions (themes, keymaps) stay on Windows.

---

## Languages

### Python

#### Install Python in WSL

```bash
sudo apt install python3 python3-pip python3-venv
which python3      # should print /usr/bin/python3
```

#### Install the Python extensions in WSL

With VS Code connected to WSL (bottom-left shows `WSL: <distro>`), open Extensions (`Ctrl+Shift+X`) and install **both** of these using **Install in WSL: <distro>**:

| Extension | ID | Purpose |
|---|---|---|
| **Python** (Microsoft) | `ms-python.python` | Language support, interpreter selection, testing, Pylance |
| **Python Debugger** (Microsoft) | `ms-python.debugpy` | Debugging (F5, breakpoints) |

Or from the VS Code terminal in WSL:

```bash
code --install-extension ms-python.python
code --install-extension ms-python.debugpy
```

Then reload: `Ctrl+Shift+P` → **Developer: Reload Window**.

Confirm both appear under **"WSL: <distro> – Installed"**, not only under "Local – Installed".

#### Create a virtual environment

In VS Code's terminal (`` Ctrl+` ``), which is a WSL bash shell:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install <packages>
```

#### Select the interpreter

`Ctrl+Shift+P` → **Python: Select Interpreter** → pick `./.venv/bin/python`.

If it isn't listed, choose **Enter interpreter path…** and type `./.venv/bin/python`.

The status bar (bottom right) should show something like `3.12.x ('.venv': venv)`.

To make it stick, create `.vscode/settings.json` in the project:

```json
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python"
}
```

#### Run without debugging

| Method | How | Best for |
|---|---|---|
| **Run Python File** | Click **▶** in the top-right of the editor → **Run Python File** (or right-click → **Run Python → Run Python File in Terminal**) | Quick one-off runs, no setup |
| **Run Without Debugging** | Select a launch configuration, then press **`Ctrl+F5`** | Using a configuration's args/env/cwd without breakpoints |
| **Tasks** | `Ctrl+Shift+P` → **Tasks: Run Task** → pick by name | Several named non-debug run setups |
| **Terminal** | `source .venv/bin/activate` then `python main.py` | Full manual control |

Named non-debug runs go in `.vscode/tasks.json`:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "Run main.py",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/python",
      "args": ["main.py", "--verbose"],
      "options": { "cwd": "${workspaceFolder}" },
      "problemMatcher": []
    },
    {
      "label": "Run tests",
      "type": "shell",
      "command": "${workspaceFolder}/.venv/bin/python",
      "args": ["-m", "pytest"],
      "problemMatcher": []
    }
  ]
}
```

#### Debug with launch configurations

Debug configurations live in `.vscode/launch.json`. To create one: open **Run and Debug** (`Ctrl+Shift+D`) → **create a launch.json file** → **Python Debugger**.

Example with several configurations:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Python: Current File",
      "type": "debugpy",
      "request": "launch",
      "program": "${file}",
      "console": "integratedTerminal"
    },
    {
      "name": "Run main.py with args",
      "type": "debugpy",
      "request": "launch",
      "program": "${workspaceFolder}/main.py",
      "args": ["--verbose"],
      "console": "integratedTerminal"
    },
    {
      "name": "Run as module",
      "type": "debugpy",
      "request": "launch",
      "module": "myapp",
      "cwd": "${workspaceFolder}"
    }
  ]
}
```

Each `name` appears in the configuration dropdown. `"type": "debugpy"` requires the **Python Debugger** extension installed in WSL.

#### Choose which configuration to run

- **Run and Debug view** (`Ctrl+Shift+D`): pick from the dropdown next to the green ▶, then press ▶ or **F5**. F5 always runs the selected configuration.
- **Command Palette**: `Ctrl+Shift+P` → **Debug: Select and Start Debugging** → pick one.
- **Status bar**: after the first run, the active configuration's name appears at the bottom; click it to switch.
- **`Ctrl+F5`** runs the selected configuration without the debugger.

#### Troubleshooting: interpreter won't select

1. **Bottom-left doesn't say `WSL: <distro>`** → you're in a Windows window and only `C:\...` Pythons will appear. Close the folder, then from the WSL terminal `cd` into the project and run `code .`.
2. **"Python: Select Interpreter" is missing or the list is empty** → the Python extension isn't installed in WSL. Install it (and Python Debugger) with **Install in WSL: <distro>**, then reload the window.
3. **`python3 -m venv` fails** → `sudo apt install python3-venv`.
4. **Debugging (F5) does nothing or errors** → the Python Debugger extension is missing on the WSL side.
5. **Launch configurations don't appear in the dropdown** → check that `.vscode/launch.json` is in the folder you opened and that the Python Debugger extension is installed in WSL.

---

## Git

### Use Git from WSL

Install Git inside WSL (step 3) and let VS Code use it when connected to WSL. Don't mix in Git for Windows for repos stored in WSL.

### Copy your Windows Git config to WSL

```bash
cp ~/.gitconfig ~/.gitconfig.bak 2>/dev/null       # back up existing WSL config
cp /mnt/c/Users/<windows-user>/.gitconfig ~/.gitconfig
```

Then fix Windows-only settings (`nano ~/.gitconfig`):

- **Line endings:**
  ```bash
  git config --global core.autocrlf input
  ```
- **Credentials** — reuse Git Credential Manager from Windows:
  ```bash
  git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/bin/git-credential-manager.exe"
  ```
  Verify the path with `ls "/mnt/c/Program Files/Git/mingw64/bin/" | grep credential`.
- **Editor / difftool paths** pointing to `C:/...` or `.exe` → switch to Linux, e.g.:
  ```bash
  git config --global core.editor "code --wait"
  ```
- **`safe.directory` entries with Windows paths** → delete them.

### View your Git config

```bash
git config --global --list                  # global settings
git config --list --show-origin             # all settings + which file they come from
cat ~/.gitconfig                            # raw file
git config --global --get-all safe.directory
```

### "Repository is potentially unsafe / owned by a different user"

VS Code shows: *"The detected Git repository is potentially unsafe as the folder is owned by someone other than the current user."* CLI shows: `fatal: detected dubious ownership in repository`.

**Quick fix:** click **Manage Unsafe Repositories** and select the repo. This adds it to `safe.directory`. Equivalent CLI:

```bash
git config --global --add safe.directory /path/to/repo
```

**Proper fix — address the cause:**

| Cause | Fix |
|---|---|
| Repo is under `/mnt/c/...` | Move it to `~/projects/` and reopen with `code .` |
| Files owned by `root` (from `sudo git clone`, etc.) | `sudo chown -R $USER:$USER /path/to/repo` |
| Folder opened from Windows via `\\wsl$\...` (bottom-left doesn't say WSL) | Close it; open from the WSL terminal with `code .` |

Check ownership with `ls -ld /path/to/repo`.

---

## Handy tips

- **Open the current WSL folder in Windows Explorer:** `explorer.exe .`
- **Browse WSL files from Windows:** `\\wsl$\<distro>\home\<you>`
- **`code .` not found in WSL:** restart the WSL terminal, or run `wsl --shutdown` in PowerShell and reopen. VS Code's Windows install must be on PATH.
- **Reload VS Code after installing extensions:** `Ctrl+Shift+P` → **Developer: Reload Window**.
