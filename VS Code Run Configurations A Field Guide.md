# VS Code Run Configurations: A Field Guide

Nov 30, 2026 · @Chad

## Index

Find a section by language or topic. Each section's tags are listed under its heading.

| Tag | Sections |
| --- | --- |
| **Languages** |  |
| `#node` | [Node.js & TypeScript](#m2wmp2szev3.6894) · [Attach](#m2wmp2szev3.17305) · [Containers](#m2wmp2szev3.22535) · [Compounds](#m2wmp2szev3.19253) |
| `#typescript` | [Node.js & TypeScript](#m2wmp2szev3.6894) |
| `#python` | [Python](#m2wmp2szev3.8584) · [Attach](#m2wmp2szev3.17305) · [Containers](#m2wmp2szev3.22535) |
| `#cpp` | [C / C++](#m2wmp2szev3.10218) · [Attach](#m2wmp2szev3.17305) · [Containers](#m2wmp2szev3.22535) |
| `#go` | [Go](#m2wmp2szev3.12169) · [Attach](#m2wmp2szev3.17305) · [Containers](#m2wmp2szev3.22535) |
| `#java` | [Java](#m2wmp2szev3.13729) · [Attach](#m2wmp2szev3.17305) · [Containers](#m2wmp2szev3.22535) |
| `#dotnet` | [.NET / C#](#m2wmp2szev3.15342) · [Attach](#m2wmp2szev3.17305) · [Containers](#m2wmp2szev3.22535) |
| `#rust` | [Rust](#m2wmp2szev3.29711) · [Containers](#m2wmp2szev3.22535) |
| **Topics** |  |
| `#basics` | [How to use](#m2wmp2szev3.61) · [Anatomy](#m2wmp2szev3.1493) · [Variables](#m2wmp2szev3.3337) |
| `#launch` | [How to use](#m2wmp2szev3.61) · [Anatomy](#m2wmp2szev3.1493) · [Node](#m2wmp2szev3.6894) · [Python](#m2wmp2szev3.8584) · [C / C++](#m2wmp2szev3.10218) · [Go](#m2wmp2szev3.12169) · [Java](#m2wmp2szev3.13729) · [.NET](#m2wmp2szev3.15342) · [Rust](#m2wmp2szev3.29711) |
| `#attach` | [Anatomy](#m2wmp2szev3.1493) · [Java](#m2wmp2szev3.13729) · [.NET](#m2wmp2szev3.15342) · [Attach](#m2wmp2szev3.17305) |
| `#variables` | [Variables](#m2wmp2szev3.3337) |
| `#tasks` | [Pre-launch tasks](#m2wmp2szev3.5542) · [C / C++](#m2wmp2szev3.10218) · [Containers](#m2wmp2szev3.22535) · [Rust](#m2wmp2szev3.29711) |
| `#tests` | [Python](#m2wmp2szev3.8584) · [Go](#m2wmp2szev3.12169) · [Rust](#m2wmp2szev3.29711) |
| `#web` | [Python](#m2wmp2szev3.8584) · [.NET](#m2wmp2szev3.15342) |
| `#browser` | [Node](#m2wmp2szev3.6894) · [Compounds](#m2wmp2szev3.19253) |
| `#containers` | [Attach](#m2wmp2szev3.17305) · [Containers](#m2wmp2szev3.22535) |
| `#remote` | [Attach](#m2wmp2szev3.17305) · [Containers](#m2wmp2szev3.22535) |
| `#multi-process` | [Containers](#m2wmp2szev3.22535) · [Compounds](#m2wmp2szev3.19253) |
| `#security` | [Variables](#m2wmp2szev3.3337) · [Attach](#m2wmp2szev3.17305) |
| `#troubleshooting` | [Containers](#m2wmp2szev3.22535) · [Troubleshooting](#m2wmp2szev3.20784) |

## How to use these guides

*Tags:* `#basics` `#launch`

Every run configuration answers the same four questions. Answer them in this order and you never need to remember syntax:

1. **Which debugger?** This is `type`. It comes from an extension, so install the language extension first.
2. **Start it or join it?** This is `request`: `launch` starts your program, `attach` connects to one that is already running.
3. **What runs, and where?** This is `program` (or `module`, `mode`…), plus `cwd`, `args` and `env`.
4. **What must happen first?** This is `preLaunchTask`, usually a build.

**Let the editor write the skeleton.** Open `.vscode/launch.json`, click **Add Configuration…** (bottom right), and pick a snippet. Inside any configuration, press **Ctrl+Space** (Cmd+Space can be taken by Spotlight on Mac, so use Ctrl+Space there too). That lists every attribute the debugger accepts. Hover over an attribute to read its description.

**You may not need a file at all.** For a quick run, open the file and press **F5**, then pick the debugger. Many extensions (Python, JavaScript, Go, Java, C#) also offer *dynamic* configurations from the Run and Debug dropdown. These are generated from your project. Create `launch.json` only when you need arguments, environment variables or a build step, or want to share the setup with your team.

**Commit `.vscode/launch.json` and `.vscode/tasks.json`.** Then nobody on the team has to recreate them from memory. Keep secrets out of them by putting those in an `envFile` that is listed in `.gitignore`.

## Anatomy of launch.json

*Tags:* `#basics` `#launch` `#attach`

Only three attributes are required everywhere: `name`, `type` and `request`. Everything else belongs to the debugger you picked, which is why no two languages look the same.

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run my app",          // label in the Run and Debug dropdown
      "type": "node",                // which debugger (set by the extension)
      "request": "launch",           // launch = start it; attach = join it

      "program": "${workspaceFolder}/src/index.js",
      "args": ["--port", "3000"],
      "cwd": "${workspaceFolder}",
      "env": { "LOG_LEVEL": "debug" },
      "envFile": "${workspaceFolder}/.env",
      "console": "integratedTerminal",

      "preLaunchTask": "build",      // a label from tasks.json
      "presentation": { "group": "app", "order": 1 }
    }
  ]
}
```

`launch.json` accepts comments and trailing commas, so annotate freely.

| Attribute | Who defines it | What it does |
| --- | --- | --- |
| `name`, `type`, `request` | VS Code (required) | Label, debugger, start or join |
| `preLaunchTask`, `postDebugTask` | VS Code | Run a `tasks.json` task before or after the session |
| `presentation` | VS Code | Groups and orders entries in the dropdown, or hides one |
| `windows`, `osx`, `linux` | VS Code | Override any attribute per operating system |
| `serverReadyAction` | VS Code | Opens a browser or starts a second debugger when a log line appears |
| `program`, `args`, `cwd`, `env`, `envFile` | Debugger (common) | What to run and with what. Names are usual, not guaranteed |
| `console` | Debugger (common) | Debug Console, integrated terminal, or external terminal |
| Everything else | Debugger | `justMyCode`, `stopOnEntry`, `MIMode`, `mode`… Discover with Ctrl+Space |

**Rule of thumb:** if an attribute isn't in the table's first five rows, check IntelliSense rather than memory. A misspelled attribute gets a yellow squiggle in the editor but is ignored at run time, so don't dismiss those warnings.

## Variables cheat sheet

*Tags:* `#basics` `#variables` `#security`

Variables keep configurations portable: no absolute paths, nothing tied to one machine. VS Code substitutes them when the session starts.

| Variable | Becomes | Typical use |
| --- | --- | --- |
| `${workspaceFolder}` | Root of the open folder | `cwd`, paths to entry points and build output |
| `${workspaceFolder:api}` | Root of the folder named `api` in a multi-root workspace | Monorepos with several roots |
| `${file}` | Full path of the active editor's file | "Debug the current file" configurations |
| `${fileDirname}` | Folder of the active file | Go packages, scripts that read sibling files |
| `${fileBasenameNoExtension}` | Active file's name without extension | Compiled C/C++ output names |
| `${relativeFile}` | Active file relative to the workspace | Test runners that want relative paths |
| `${env:HOME}` | An environment variable | Toolchain or SDK locations |
| `${config:python.defaultInterpreterPath}` | A VS Code setting | Reusing what's already configured |
| `${command:pickProcess}` | A process you pick from a list | Attach configurations |
| `${input:name}` | Your answer to a prompt (see below) | Arguments that change run to run |
| `${pathSeparator}` | `/` or `\` | Cross-platform paths |

**Prompt for values instead of editing the file.** Define `inputs` at the top level of `launch.json` (it works in `tasks.json` too):

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run with chosen env",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/src/index.js",
      "args": ["--env", "${input:targetEnv}", "--user", "${input:userId}"]
    }
  ],
  "inputs": [
    { "id": "targetEnv", "type": "pickString", "description": "Environment",
      "options": ["dev", "staging"], "default": "dev" },
    { "id": "userId", "type": "promptString", "description": "User ID to load" }
  ]
}
```

**Keep secrets in an env file.** `"envFile": "${workspaceFolder}/.env"` loads `KEY=value` lines, and `env` entries override them. Commit a `.env.example`, not the real file.

**Override per operating system** instead of keeping three copies:

```json
"program": "${workspaceFolder}/build/app",
"windows": { "program": "${workspaceFolder}/build/app.exe" }
```

## Pre-launch tasks

*Tags:* `#tasks`

`tasks.json` holds the steps that run before a debug session, such as a build or a container start. `launch.json` refers to one by its `label` in `preLaunchTask`. If the labels don't match exactly, you get "Could not find the task".

**Generate it rather than write it:** run **Terminal → Configure Default Build Task**. VS Code lists tasks it can detect (npm scripts, `tsc`, Make, Gradle, `dotnet build`…) and writes the entry for you.

```json
// .vscode/tasks.json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build",
      "type": "shell",
      "command": "npm run build",
      "group": { "kind": "build", "isDefault": true },
      "problemMatcher": "$tsc"
    }
  ]
}
```

```json
// .vscode/launch.json (the matching entry)
"preLaunchTask": "build"
```

**Three patterns cover most needs:**

- **Build, then debug.** Use a task that exits. The session starts only if the task succeeds. Add a `problemMatcher` so compile errors show in the Problems panel.
- **Start a watcher or server, then debug.** Use a task that never exits, with `"isBackground": true` and a problem matcher whose `background.beginsPattern` and `endsPattern` tell VS Code when it's ready. Without them, the debugger waits forever.
- **Several steps.** Chain tasks with `"dependsOn": ["clean", "build"]` and `"dependsOrder": "sequence"`.

Use `postDebugTask` to clean up after the session, for example stopping a container.

## Guide: Node.js & TypeScript

*Tags:* `#node` `#typescript` `#launch` `#browser`

The debugger is built into VS Code, so there's nothing to install. Use `type: "node"` for Node, and `"chrome"` or `"msedge"` for browser code.

**Fastest path, no config:** open the **JavaScript Debug Terminal** from the Command Palette. Run anything you normally would there (`npm run dev`, `npx jest`, `node script.js`), and breakpoints just work.

**Run a script or entry point**

```json
{
  "name": "Node: run app",
  "type": "node",
  "request": "launch",
  "program": "${workspaceFolder}/src/index.js",
  "envFile": "${workspaceFolder}/.env",
  "skipFiles": ["<node_internals>/**", "**/node_modules/**"]
}
```

**Run an npm script** (`dev`, `start`…)

```json
{
  "name": "npm run dev",
  "type": "node",
  "request": "launch",
  "runtimeExecutable": "npm",
  "runtimeArgs": ["run", "dev"],
  "console": "integratedTerminal"
}
```

**TypeScript.** There are two options:

- **Compile first.** Set `"preLaunchTask": "tsc: build - tsconfig.json"` and point `outFiles` at the output, e.g. `["${workspaceFolder}/dist/**/*.js"]`. Turn on `"sourceMap": true` in `tsconfig.json` so breakpoints map back to your `.ts` files.
- **Run TS directly** with a loader: `"runtimeArgs": ["--import", "tsx"]` and `"program": "${workspaceFolder}/src/index.ts"`. Recent Node versions can also strip types natively, which needs no loader.

**Front-end app in the browser** (dev server already running):

```json
{
  "name": "Chrome: localhost",
  "type": "chrome",
  "request": "launch",
  "url": "http://localhost:5173",
  "webRoot": "${workspaceFolder}"
}
```

**Gotchas**

- Breakpoints show as hollow grey circles when source maps aren't found. Check `outFiles` and `sourceMap` first.
- Use `"console": "integratedTerminal"` if your program reads from stdin. The Debug Console can't take input.

## Guide: Python (debugpy)

*Tags:* `#python` `#launch` `#web` `#tests`

Install the **Python** extension, which brings the **Python Debugger** extension with it. Use `type: "debugpy"`. The old `"python"` type is deprecated, so if you copy an older snippet, change that line. The interpreter comes from the one picked in the status bar. Override it with `"python": "/path/to/python"` only when you have to.

**Current file**

```json
{
  "name": "Python: current file",
  "type": "debugpy",
  "request": "launch",
  "program": "${file}",
  "console": "integratedTerminal"
}
```

**A module or package** (`python -m mypkg.cli --verbose`). Use `module` *instead of* `program`, never both:

```json
{
  "name": "Python: mypkg.cli",
  "type": "debugpy",
  "request": "launch",
  "module": "mypkg.cli",
  "args": ["--verbose"],
  "cwd": "${workspaceFolder}",
  "envFile": "${workspaceFolder}/.env"
}
```

**Web frameworks** follow the same module pattern:

| Framework | `module` | `args` | Extra |
| --- | --- | --- | --- |
| Django | (use `program`: `${workspaceFolder}/manage.py`) | `["runserver", "--noreload"]` | `"django": true` |
| Flask | `flask` | `["run", "--no-debugger", "--no-reload"]` | `"env": {"FLASK_APP": "app.py"}`, `"jinja": true` |
| FastAPI | `uvicorn` | `["main:app", "--port", "8000"]` | `"jinja": true` if you use templates |
| pytest | `pytest` | `["-x", "tests/"]` | Or use the Testing panel's **Debug Test** |

Turn off the framework's own reloader or debugger (`--noreload`, `--no-debugger`). Otherwise your breakpoints land in a child process the debugger isn't watching.

**Gotchas**

- Breakpoints in library code are skipped by default. Set `"justMyCode": false` to step into dependencies.
- `ModuleNotFoundError` only when debugging usually means the wrong `cwd`, or a missing `"env": {"PYTHONPATH": "${workspaceFolder}/src"}`.

## Guide: C / C++

*Tags:* `#cpp` `#launch` `#tasks`

Install Microsoft's **C/C++** extension. C and C++ are the hardest case because VS Code doesn't compile anything for you. You always need two pieces: a **build task** that produces a binary with debug symbols, and a **launch config** that runs it.

**Pick the debugger type by platform:**

| Platform | `type` | Debugger underneath | Notes |
| --- | --- | --- | --- |
| Linux | `cppdbg` | GDB | Set `"MIMode": "gdb"` |
| macOS | `cppdbg` | LLDB | Set `"MIMode": "lldb"`. The CodeLLDB extension (`type: "lldb"`) is a popular alternative |
| Windows, MSVC | `cppvsdbg` | Visual Studio debugger | Run VS Code from a Developer Command Prompt so `cl.exe` is found |
| Windows, MinGW | `cppdbg` | GDB | Set `miDebuggerPath` to `gdb.exe` |

**1. Build task.** The `-g` flag is what makes debugging possible:

```json
// .vscode/tasks.json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build active file",
      "type": "shell",
      "command": "g++",
      "args": ["-g", "-O0", "${file}", "-o", "${fileDirname}/${fileBasenameNoExtension}"],
      "group": { "kind": "build", "isDefault": true },
      "problemMatcher": ["$gcc"]
    }
  ]
}
```

**2. Launch config**

```json
{
  "name": "C++: debug active file",
  "type": "cppdbg",
  "request": "launch",
  "program": "${fileDirname}/${fileBasenameNoExtension}",
  "args": [],
  "cwd": "${fileDirname}",
  "MIMode": "gdb",
  "preLaunchTask": "build active file",
  "setupCommands": [
    { "text": "-enable-pretty-printing", "ignoreFailures": true }
  ]
}
```

**Real projects use CMake.** With the **CMake Tools** extension, skip both files. Pick a kit and target in the status bar and use **CMake: Debug**. If you still want a `launch.json`, set `"program": "${command:cmake.launchTargetPath}"` so it follows the selected target.

**Gotchas**

- Variables show as `<optimized out>`: you're debugging a Release build. Use `-O0 -g` or the `Debug` CMake build type.
- The extension's **"Add Debug Configuration"** button (the gear in the editor title bar on a `.c` or `.cpp` file) generates both files for the compiler it detects.

## Guide: Go (Delve)

*Tags:* `#go` `#launch` `#tests`

Install the **Go** extension. It installs Delve (`dlv`) the first time you debug. Use `type: "go"`. The attribute to learn is `mode`, which says what kind of thing you're running.

| `request` | `mode` | `program` points at | Use it for |
| --- | --- | --- | --- |
| `launch` | `auto` | A file or package folder | Default. Picks `debug` or `test` from the open file |
| `launch` | `debug` | A `main` package folder | Building and running an app |
| `launch` | `test` | A package folder | Running that package's tests |
| `launch` | `exec` | A prebuilt binary | Binaries built with `-gcflags=all="-N -l"` |
| `attach` | `local` | (uses `processId`) | Attaching to a running process |
| `attach` | `remote` | (uses `host`, `port`) | Joining a headless `dlv` server |

**Launch the package of the open file**

```json
{
  "name": "Go: launch package",
  "type": "go",
  "request": "launch",
  "mode": "auto",
  "program": "${fileDirname}",
  "args": [],
  "envFile": "${workspaceFolder}/.env"
}
```

**A specific binary in `cmd/`**

```json
{
  "name": "Go: api server",
  "type": "go",
  "request": "launch",
  "mode": "debug",
  "program": "${workspaceFolder}/cmd/api",
  "buildFlags": "-tags=integration",
  "args": ["--config", "dev.yaml"]
}
```

**One test function.** The run/debug links that appear above each `func TestXxx` usually save you writing this:

```json
{
  "name": "Go: one test",
  "type": "go",
  "request": "launch",
  "mode": "test",
  "program": "${fileDirname}",
  "args": ["-test.run", "^TestCheckout$", "-test.v"]
}
```

**Gotcha:** `program` takes a **folder** for a package, not `main.go`. Pointing at a single file only compiles that file, which breaks as soon as `main` uses another file in the package.

## Guide: Java

*Tags:* `#java` `#launch` `#attach`

Install the **Extension Pack for Java**, which includes Red Hat's language support and Microsoft's debugger. Use `type: "java"`. Java needs the least configuration because the debugger reads the classpath from Maven or Gradle. Usually you click **Run | Debug** above `main()` and you're done.

Write a `launch.json` when you need arguments, JVM flags or a fixed entry point:

```json
{
  "name": "Java: API server",
  "type": "java",
  "request": "launch",
  "mainClass": "com.example.api.Application",
  "projectName": "api",
  "args": ["--server.port=8081"],
  "vmArgs": ["-Xmx1g", "-Dspring.profiles.active=dev"],
  "envFile": "${workspaceFolder}/.env"
}
```

| Attribute | What to put | Why it matters |
| --- | --- | --- |
| `mainClass` | Fully qualified name, or `${file}` | The only required launch field |
| `projectName` | Maven `artifactId` or Gradle project name | Needed in multi-module builds, or classes and expressions won't resolve |
| `args` | Program arguments | Read by `main(String[] args)` |
| `vmArgs` | JVM flags and `-D` properties | Memory, profiles, system properties |
| `console` | `integratedTerminal` (default) or `internalConsole` | Keep the terminal if you read stdin |

**Attach to a running JVM** (e.g. `mvn spring-boot:run` or an app server). Start the JVM with `-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005`, then:

```json
{
  "name": "Java: attach :5005",
  "type": "java",
  "request": "attach",
  "hostName": "localhost",
  "port": 5005
}
```

**Gotcha:** "Could not find or load main class" usually means the project hasn't finished importing. Check the Java status item in the status bar, then run **Java: Clean Java Language Server Workspace** if it's stuck.

## Guide: .NET / C#

*Tags:* `#dotnet` `#launch` `#attach` `#web`

There are two styles. Pick one per project and don't mix them in one configuration.

| Style | `type` | Extension | Where settings live | Choose it when |
| --- | --- | --- | --- | --- |
| Project-driven (recommended) | `dotnet` | C# Dev Kit | `.csproj` + `Properties/launchSettings.json` | You use C# Dev Kit; you share launch profiles with Visual Studio users |
| Manual | `coreclr` (`clr` for .NET Framework on Windows) | C# | `launch.json` + a build task | No Dev Kit, attaching, or you need full control |

**Project-driven.** Press F5 and pick **C#**, or write the short form. Arguments, environment variables and URLs go in `launchSettings.json` profiles, not here:

```json
{
  "name": "C#: Api",
  "type": "dotnet",
  "request": "launch",
  "projectPath": "${workspaceFolder}/src/Api/Api.csproj"
  // optional: "launchConfigurationId" picks a launchSettings.json profile.
  // Let IntelliSense fill it in, because its format is easy to get wrong.
}
```

**Manual.** `program` points at the built `.dll`, so it has to match your target framework folder:

```json
{
  "name": ".NET: Api",
  "type": "coreclr",
  "request": "launch",
  "preLaunchTask": "build",
  "program": "${workspaceFolder}/src/Api/bin/Debug/net10.0/Api.dll",
  "args": [],
  "cwd": "${workspaceFolder}/src/Api",
  "env": { "ASPNETCORE_ENVIRONMENT": "Development" },
  "serverReadyAction": {
    "action": "openExternally",
    "pattern": "\\bNow listening on:\\s+(https?://\\S+)"
  }
}
```

The matching `build` task runs `dotnet build` on the `.csproj` with `"problemMatcher": "$msCompile"`.

**Attach to a running process:** `"type": "coreclr", "request": "attach", "processId": "${command:pickProcess}"`.

**Gotcha:** after you change the target framework (e.g. `net8.0` to `net10.0`), a manual config fails with "program does not exist". Update the `bin/Debug/<tfm>/` part of `program`. The project-driven style avoids this.

## Guide: Rust

*Tags:* `#rust` `#launch` `#tests` `#tasks`

Install **rust-analyzer** for the language support and **CodeLLDB** (`vadimcn.vscode-lldb`) for the debugger. Use `type: "lldb"`. Rust's trick is the `cargo` block: CodeLLDB runs the Cargo build for you and finds the binary it produced, so you don't need `program` or a `preLaunchTask`.

**Fastest path, no config:** click **Debug** above `fn main()` or any `#[test]` (the links rust-analyzer adds). Or run **LLDB: Generate Launch Configurations from Cargo.toml** to get one entry per binary and test target.

**Run a binary**

```json
{
  "name": "Rust: debug my-app",
  "type": "lldb",
  "request": "launch",
  "cargo": {
    "args": ["build", "--bin=my-app", "--package=my-app"],
    "filter": { "name": "my-app", "kind": "bin" }
  },
  "args": ["--config", "dev.toml"],
  "cwd": "${workspaceFolder}",
  "env": { "RUST_LOG": "debug", "RUST_BACKTRACE": "1" }
}
```

**Run tests.** `--no-run` builds the test binary without running it, so the debugger can launch it:

```json
{
  "name": "Rust: unit tests",
  "type": "lldb",
  "request": "launch",
  "cargo": {
    "args": ["test", "--no-run", "--lib", "--package=my-app"],
    "filter": { "name": "my-app", "kind": "lib" }
  },
  "args": ["checkout::", "--nocapture"]
}
```

The `args` after the build are for the test binary: a name filter, then `--nocapture` so `println!` output shows.

| Attribute | What to put | Why it matters |
| --- | --- | --- |
| `cargo.args` | The `cargo build` or `cargo test --no-run` arguments | Which target to build |
| `cargo.filter` | `name` + `kind` (`bin`, `lib`, `test`, `example`) | Picks the right binary when a build makes several |
| `args` | Arguments for your program or test binary | Passed after the build |
| `sourceLanguages` | `["rust"]` | Better formatting of `Vec`, `String`, `Option` and so on |

**Gotchas**

- Variables missing or stepping jumps around: you're debugging a release build. Debug the default `dev` profile, or add `debug = true` under `[profile.release]` in `Cargo.toml`.
- **Windows with the MSVC toolchain:** CodeLLDB works, but the **C/C++** extension's `cppvsdbg` often shows Rust types better there. Point its `program` at `${workspaceFolder}/target/debug/my-app.exe` and build with a `cargo build` task.

## Attach, remote and container debugging

*Tags:* `#attach` `#remote` `#containers` `#security` `#node` `#python` `#cpp` `#go` `#java` `#dotnet`

Attaching follows the same pattern in every language: **start the program with its debug server listening, then point an `attach` config at it.** Use attach when something else launches your program, like a server, a container, a test harness or another machine.

| Language | Start the target with | Attach config essentials |
| --- | --- | --- |
| Node | `node --inspect=0.0.0.0:9229 app.js` | `"type": "node"`, `"port": 9229` |
| Python | `python -m debugpy --listen 0.0.0.0:5678 --wait-for-client app.py` | `"type": "debugpy"`, `"connect": {"host": "localhost", "port": 5678}` |
| Go | `dlv dap --listen=:2345` | `"type": "go"`, `"mode": "remote"`, `"port": 2345` |
| Java | JVM flag `-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005` | `"type": "java"`, `"hostName"`, `"port": 5005` |
| .NET | Any running process | `"type": "coreclr"`, `"processId": "${command:pickProcess}"` |
| C/C++ | Any running process, or `gdbserver :2000 ./app` | `"type": "cppdbg"`, `"processId"` or `"miDebuggerServerAddress": "host:2000"` |

**Code in a container or on another machine** needs one extra setting: a **path mapping**, so the debugger knows `/app/main.py` in the container is `src/main.py` on your disk. Without it, the program runs but breakpoints never hit.

```json
{
  "name": "Python: attach to container",
  "type": "debugpy",
  "request": "attach",
  "connect": { "host": "localhost", "port": 5678 },
  "pathMappings": [
    { "localRoot": "${workspaceFolder}/src", "remoteRoot": "/app" }
  ]
}
```

The mapping attribute has a different name in each debugger: `pathMappings` (Python), `localRoot`/`remoteRoot` (Node), `substitutePath` (Go), `sourceFileMap` (C/C++, .NET).

**Often simpler: don't attach remotely at all.** Use **Dev Containers** or **Remote - SSH** to open VS Code *inside* the container or machine. Then your ordinary `launch` configs run there, with no ports to expose and no path mappings.

**Security:** an open debug port lets anyone who reaches it run code in your process. The `0.0.0.0` in the table is for inside a container only. Publish the port to the host's localhost (`-p 127.0.0.1:5678:5678`), and use an SSH tunnel for remote machines rather than exposing the port to the network.

## Developing in containers

*Tags:* `#containers` `#remote` `#multi-process` `#tasks` `#troubleshooting` `#node` `#python` `#cpp` `#go` `#java` `#dotnet` `#rust`

The best way to debug in a container is to **run VS Code inside it** with the **Dev Containers** extension. The language guides above then work as they are. Your `launch.json` and `tasks.json` run inside the container, with no ports to expose and no path mappings. Attaching from outside (previous section) is for containers you can't open that way.

**Three ways to work with containers, and when to use each:**

| Approach | What runs where | Use it when |
| --- | --- | --- |
| Dev Container | VS Code server, toolchain and debugger all inside the container | Day-to-day development. Gives every teammate the same setup |
| Dev Container on Compose | As above, inside one service of a `docker-compose.yml` stack | Your app needs a database, cache or other services |
| Attach to a running container | App in the container, debugger UI on your machine | Debugging a production-like image you don't want to change |

### 1. A Dev Container

Add `.devcontainer/devcontainer.json` to the repo, then run **Dev Containers: Reopen in Container**. Or use **Dev Containers: Add Dev Container Configuration Files…** to pick a template. This one is for Python:

```json
// .devcontainer/devcontainer.json
{
  "name": "my-app",
  "image": "mcr.microsoft.com/devcontainers/python:3",
  "forwardPorts": [8000],
  "postCreateCommand": "pip install -r requirements.txt",
  "customizations": {
    "vscode": {
      "extensions": ["ms-python.python", "ms-python.debugpy"]
    }
  }
}
```

To use another language, change the image, the extensions and the setup command:

| Language | `image` | `extensions` | `postCreateCommand` | Extra |
| --- | --- | --- | --- | --- |
| Node / TypeScript | `mcr.microsoft.com/devcontainers/typescript-node:22` | (debugger is built in) | `npm ci` | — |
| Python | `mcr.microsoft.com/devcontainers/python:3` | `ms-python.python`, `ms-python.debugpy` | `pip install -r requirements.txt` | — |
| Go | `mcr.microsoft.com/devcontainers/go:1` | `golang.go` | `go mod download` | Delve needs ptrace (see below) |
| C / C++ | `mcr.microsoft.com/devcontainers/cpp` | `ms-vscode.cpptools`, `ms-vscode.cmake-tools` | `cmake -B build -DCMAKE_BUILD_TYPE=Debug` | GDB needs ptrace (see below) |
| Java | `mcr.microsoft.com/devcontainers/java:21` | `vscjava.vscode-java-pack` | `./mvnw -q dependency:resolve` or `./gradlew build -x test` | — |
| .NET | `mcr.microsoft.com/devcontainers/dotnet:10.0` | `ms-dotnettools.csdevkit` | `dotnet restore` | — |
| Rust | `mcr.microsoft.com/devcontainers/rust:1` | `rust-lang.rust-analyzer`, `vadimcn.vscode-lldb` | `cargo fetch` | LLDB needs ptrace (see below) |

For Go, C/C++ and Rust, allow the debugger to trace processes:

```json
"capAdd": ["SYS_PTRACE"],
"securityOpt": ["seccomp=unconfined"]
```

Need a tool the image lacks? Add a **feature** instead of writing a Dockerfile, e.g. `"features": { "ghcr.io/devcontainers/features/docker-in-docker:2": {} }`.

### 2. Dev Container on Docker Compose

Point `devcontainer.json` at your Compose file and name the service VS Code should run in. The other services start alongside it and are reachable by service name (`db:5432`), not `localhost`.

```yaml
# .devcontainer/docker-compose.yml
services:
  app:
    build: { context: .., dockerfile: .devcontainer/Dockerfile }
    volumes:
      - ..:/workspaces/my-app:cached
    command: sleep infinity        # keep it alive; VS Code runs your app
    environment:
      DATABASE_URL: postgres://dev:dev@db:5432/app
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: dev
      POSTGRES_DB: app
```

```json
// .devcontainer/devcontainer.json
{
  "name": "my-app + postgres",
  "dockerComposeFile": "docker-compose.yml",
  "service": "app",
  "workspaceFolder": "/workspaces/my-app",
  "forwardPorts": [8000]
}
```

`command: sleep infinity` is the key line. The container idles while you start and stop the app with F5, so your normal launch config is the debugger.

### 3. Attaching to an app container

When you can't reopen VS Code inside the container, start the app with its debug server listening and publish that port to your machine's localhost. The **Attach** section has the attach configs and path mappings.

```yaml
# docker-compose.debug.yml (layered on top: docker compose -f docker-compose.yml -f docker-compose.debug.yml up)
services:
  api:
    command: python -m debugpy --listen 0.0.0.0:5678 --wait-for-client -m uvicorn main:app --host 0.0.0.0
    ports:
      - "127.0.0.1:5678:5678"
      - "127.0.0.1:8000:8000"
```

The `command` line for each language:

| Language | Debug `command` in the container | Port |
| --- | --- | --- |
| Node | `node --inspect=0.0.0.0:9229 src/index.js` | 9229 |
| Python | `python -m debugpy --listen 0.0.0.0:5678 --wait-for-client app.py` | 5678 |
| Go | `dlv exec ./app --headless --listen=:2345 --accept-multiclient --api-version=2` (build with `-gcflags=all="-N -l"`) | 2345 |
| Java | `java -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005 -jar app.jar` | 5005 |
| C / C++ | `gdbserver 0.0.0.0:2000 ./app` | 2000 |
| .NET | Install `vsdbg` in the image, then attach with `pipeTransport` through `docker exec` | none |

To start the stack and attach in one F5, add a `preLaunchTask` that runs the `docker compose … up -d` command above and a `postDebugTask` that runs `down`.

### Container gotchas

- **Servers must listen on `0.0.0.0` inside the container.** An app bound to `127.0.0.1` there can't be reached from outside, even with the port forwarded.
- **File watching misses changes** on Windows and macOS bind mounts. Clone the repo into a container volume (**Dev Containers: Clone Repository in Container Volume**), or turn on polling (`CHOKIDAR_USEPOLLING=true`, `WATCHPACK_POLLING=true`).
- **Files created in the container are owned by root on Linux hosts.** The `mcr.microsoft.com/devcontainers` images use a non-root user (`vscode` or `node`) whose ID matches yours. Keep `"remoteUser"` set to it.
- **Rebuild after you change `devcontainer.json`** with **Dev Containers: Rebuild Container**. Changes don't apply to a container that's already running.
- **Breakpoints never hit when attaching:** the path mapping doesn't match the folder the image copies code into. Check `WORKDIR` in the Dockerfile.

## Compounds: debugging several processes at once

*Tags:* `#multi-process` `#browser` `#node`

A **compound** starts several configurations with one F5, for example an API and its front end, or a server and a worker. Define each configuration normally, then list them by `name`:

```json
{
  "version": "0.2.0",
  "configurations": [
    { "name": "API", "type": "node", "request": "launch", "program": "${workspaceFolder}/api/index.js",
      "presentation": { "hidden": true } },
    { "name": "Web", "type": "chrome", "request": "launch", "url": "http://localhost:5173",
      "webRoot": "${workspaceFolder}/web", "presentation": { "hidden": true } }
  ],
  "compounds": [
    {
      "name": "Full stack",
      "configurations": ["API", "Web"],
      "preLaunchTask": "start web dev server",
      "stopAll": true
    }
  ]
}
```

- `stopAll: true` stops every session when you stop one.
- A compound's `preLaunchTask` runs once, before all of them start.
- `"presentation": { "hidden": true }` keeps the parts out of the dropdown so only the compound shows. Remove it if you also run the parts alone.
- Mixing languages is fine, e.g. a Python API plus a Chrome front end.
- **Multi-root workspaces:** put shared compounds in the `.code-workspace` file under `"launch"`, and refer to a folder's config as `{ "name": "API", "folder": "api" }`.

## Troubleshooting checklist

*Tags:* `#troubleshooting`

Most failures come from one of six symptoms. Find yours in the left column:

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| "Configured debug type 'X' is not supported" | The extension isn't installed, or the `type` is outdated | Install the extension. Use `debugpy`, not `python`, and `node`, not `pwa-node` |
| "Could not find the task 'build'" | `preLaunchTask` doesn't match a `label` in `tasks.json` exactly | Copy the label exactly. It is case-sensitive |
| Debugger waits forever before starting | A background `preLaunchTask` (watcher or server) never signals it's ready | Add `isBackground` and a problem matcher with `beginsPattern`/`endsPattern` |
| Breakpoints are hollow or grey | Source maps or symbols are missing, or the path mapping is wrong | TS/JS: `sourceMap` + `outFiles`. C/C++/Go: build with debug flags. Remote: fix the path mapping |
| Breakpoints never hit, but the program runs | You're debugging a different process: a reloader child, the wrong binary, or a stale build | Turn off reloaders, check `program` points at the fresh build, check `preLaunchTask` ran |
| Works in the terminal, fails under F5 | Different `cwd`, environment or interpreter | Set `cwd` explicitly, add the `envFile`, check the interpreter/SDK picker in the status bar |

**When the table doesn't help:**

1. Read the **Debug Console** and the extension's **Output** channel (e.g. "Python Debugger", "Go", "C#"). The real error is usually there.
2. Hover over yellow squiggles in `launch.json`. A misspelled attribute is the most common silent failure.
3. Turn on the debugger's own logging (`"trace": true` for Node, `"logToFile": true` for Python, `"logging": {...}` for C/C++ and .NET) and reproduce the problem.
4. Rebuild from a snippet: **Add Configuration…** → the generic template, then add back your changes one at a time.
