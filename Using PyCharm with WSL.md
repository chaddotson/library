# Using PyCharm with Source and Interpreter on WSL

Dec 6, 2026 · @Chad

PyCharm can work with code and a Python interpreter that both live in WSL in two ways. In the first, PyCharm runs on Windows and uses the WSL interpreter. In the second, PyCharm's backend runs inside WSL. Start with Option 1 and switch to Option 2 if large projects feel slow.

## Option 1: Windows PyCharm with a WSL interpreter

This is the usual setup. The IDE runs on Windows, and your code, interpreter, terminal and Git all run in Linux.

1. **Prepare WSL.** Keep your code in the Linux filesystem, such as `~/projects/myapp`, not under `/mnt/c/...`. Access across that boundary is slow. Inside the distro, run `sudo apt install python3 python3-venv rsync`. PyCharm needs rsync.
2. **Open the project from its WSL path.** In PyCharm, choose File → Open and enter `\\wsl$\Ubuntu\home\<you>\projects\myapp`. On newer Windows, `\\wsl.localhost\Ubuntu\...` also works. When PyCharm finds Python files there, it offers to create a WSL-based interpreter, or shows a banner asking you to discover Python in the distro.
3. **Add the interpreter yourself if no prompt appears.** Click the interpreter selector in the bottom-right corner and choose **Add New Interpreter → On WSL**. Wait for PyCharm to detect Linux and finish introspection. Then pick a virtualenv, conda or uv environment, either new or existing. PyCharm sets the default path mappings when you finish. Creating the venv inside WSL, such as `~/projects/myapp/.venv`, works well.
4. **Point the terminal at WSL.** A project opened from `\\wsl$` usually gets a WSL terminal, and Git can come from WSL too. If you get PowerShell instead, go to Settings → Tools → Terminal and set Shell path to `wsl.exe`. To choose a specific distro, use `wsl.exe -d Ubuntu`.
5. **Fix the debugger if it hangs.** On WSL 2, the debugger can fail when the Windows firewall blocks traffic from the WSL IP. Add an inbound Windows Defender Firewall rule for the `vEthernet (WSL)` interface, or turn on mirrored networking in `.wslconfig`.

## Option 2: Remote Development backend inside WSL

This option runs indexing, the interpreter, Git and the terminal natively in Linux, so large projects usually feel much faster.

- On the Welcome screen, choose **Remote Development → WSL**. Then pick your distro and project folder.
- PyCharm installs a backend inside WSL. A thin client runs on Windows, and nothing goes through `\\wsl$`.
- Trade-offs: some plugins only run on the client side, and the first setup downloads the backend.

## Tips and troubleshooting

- **Code under `/mnt/c`:** It works with a WSL interpreter, but indexing is slow and file watchers can misbehave. Move the repo into the Linux filesystem.
- **Licensing:** WSL interpreter support has historically been a paid Professional feature. Check whether your license covers it on the current unified PyCharm.
- **Distro not detected:** Run `wsl -l -v` to confirm the distro is WSL 2, and make sure `python3` is on its PATH.

## Sources

- [Configure an interpreter using WSL — PyCharm Help](https://jetbrains.com/help/pycharm/using-wsl-as-a-remote-interpreter.html)
- [PyCharm 2025.3 Help: WSL interpreter](https://www.jetbrains.com/help/pycharm/2025.3/using-wsl-as-a-remote-interpreter.html)
- [PyCharm 2022.2 Help: terminal and debugging in WSL](https://www.jetbrains.com/help/pycharm/2022.2/using-wsl-as-a-remote-interpreter-1.html)
- [PyCharm 2021.1 EAP 4: WSL 2 Support (JetBrains blog)](https://blog.jetbrains.com/?p=121765/)
