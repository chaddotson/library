# Podman Quadlet guide

A **Quadlet** is a text file that tells Podman how to run a container or create a resource such as a volume or network. Podman translates that file into a service that systemd can start, stop, monitor, and restart.

This guide takes you from an empty configuration directory to a local Nginx web server. An optional second example runs PostgreSQL 17 with persistent storage, a dedicated network, and a password stored as a Podman secret.

**Contents**

- [How Quadlet works](#how-quadlet-works)
- [Check your setup](#check-your-setup)
- [Run Nginx as a rootless service](#run-nginx-as-a-rootless-service)
- [Choose when the service starts](#choose-when-the-service-starts)
- [Manage and update a service](#manage-and-update-a-service)
- [Run PostgreSQL with persistent storage](#run-postgresql-with-persistent-storage)
- [Troubleshooting](#troubleshooting)
- [Remove the examples](#remove-the-examples)
- [Reference](#reference)

## How Quadlet works

Suppose you want a web server to return after a reboot and restart if it crashes. You can keep the image, port mapping, and restart policy together in one file, `nginx.container`. The filename determines the service name by default.

```mermaid
flowchart TD
    A["nginx.container"] --> B["Podman systemd generator"]
    B --> C["nginx.service"]
    D["systemctl --user start nginx.service"] --> C
    C --> E["Podman runs the Nginx container"]
```

When systemd starts or you run `systemctl --user daemon-reload`, the generator reads your Quadlets and creates the service definitions. **Reloading makes the new definition available.** To apply it to a running container, restart the service.

| If you want to… | A good starting point |
| --- | --- |
| Try an image or run a one-off command | `podman run` |
| Run a long-lived Linux service with systemd startup rules, dependencies, and logs | Quadlet |
| Define several related services in one YAML project | Compose |

Quadlets also work well for related services on one host. You can keep the files in version control and let containers refer to shared networks and volumes by filename.

## Check your setup

Use a Linux host with systemd, Podman with Quadlet support, and cgroup v2. Run the examples in **Bash as your regular user**. You will also need `curl` for the web check and access to Docker Hub for the first image pulls.

```bash
podman --version
podman info --format '{{.Host.CgroupsVersion}}'
systemctl --user list-units --type=service --no-pager
```

The second command should print `v2`. The third should list services without a bus connection error. Check `man podman-systemd.unit` for the settings available in your installed version.

| Mode | Usual location for your Quadlets | Service commands | Typical startup target |
| --- | --- | --- | --- |
| Rootless, under your account | `~/.config/containers/systemd/` | `systemctl --user` | `default.target` |
| Rootful, managed system-wide | `/etc/containers/systemd/` | `sudo systemctl` | `multi-user.target` |

The examples use the rootless location. If you set `XDG_CONFIG_HOME`, use its `containers/systemd/` subdirectory. Create the directory and set a shell variable for the commands below.

```bash
quadlet_dir="${XDG_CONFIG_HOME:-$HOME/.config}/containers/systemd"
mkdir -p "$quadlet_dir"
```

Run those two lines again if you open a new shell. The file-writing commands below overwrite files with the same names. Use fresh names if you already have services, containers, or data with these names.

## Run Nginx as a rootless service

### 1. Define the container

Copy this whole block into Bash, including the final `EOF` line. It writes `nginx.container` in your Quadlet directory.

```bash
cat > "$quadlet_dir/nginx.container" <<'EOF'
[Unit]
Description=Nginx web server

[Container]
Image=docker.io/library/nginx:alpine
ContainerName=nginx
PublishPort=127.0.0.1:8080:80

[Service]
Restart=always
RestartSec=5
TimeoutStartSec=300

[Install]
WantedBy=default.target
EOF
```

| Section | What it does in this example |
| --- | --- |
| `[Unit]` | Gives the service a description. This section can also set dependencies and startup order. |
| `[Container]` | Selects the image, names the container `nginx`, and maps port 8080 on the host's loopback address to port 80 in the container. |
| `[Service]` | Allows five minutes for startup, including the first image pull. If the container exits, systemd waits five seconds before restarting it. An explicit `systemctl stop` keeps it stopped. |
| `[Install]` | Starts Nginx when your user manager reaches its default target. |

The web server is reachable only from the host. For a different local port, change the middle number in `127.0.0.1:8080:80` and use that port in the test below.

### 2. Generate and start the service

```bash
systemctl --user daemon-reload
systemctl --user start nginx.service
systemctl --user status nginx.service --no-pager
```

Look for `active (running)`. The first start can take longer while Podman downloads the image.

### 3. Verify the web server

```bash
podman ps
curl -fsS http://127.0.0.1:8080/
```

You should see `nginx` in the container list and HTML containing **Welcome to nginx!** You can also open [the local Nginx page](http://127.0.0.1:8080/) in a browser on the same machine.

## Choose when the service starts

The generator reads `[Install]` each time it creates the service. **Skip `systemctl enable` for generated Quadlet services.** Set the startup behavior in the Quadlet itself.

| Desired behavior | Configuration |
| --- | --- |
| Start only when requested | Omit `[Install]` and reload systemd. |
| Start with your user session | Keep `WantedBy=default.target`. Normally the user manager starts at login. |
| Start at boot before login and keep running after logout | Keep `WantedBy=default.target` and enable lingering for your account. |

For the third option, run the following commands. The first may need administrator authorization.

```bash
loginctl enable-linger "$USER"
loginctl show-user "$USER" -p Linger
```

Expect `Linger=yes`. Lingering affects **all user services for your account**. To reverse this change, run `loginctl disable-linger "$USER"` only if you enabled it for this exercise and other services do not rely on it.

## Manage and update a service

| Task | Command |
| --- | --- |
| Start | `systemctl --user start nginx.service` |
| Stop | `systemctl --user stop nginx.service` |
| Restart | `systemctl --user restart nginx.service` |
| Check status | `systemctl --user status nginx.service` |
| Inspect the generated unit | `systemctl --user cat nginx.service` |
| Read recent service logs | `journalctl --user -u nginx.service -n 50 --no-pager` |
| Follow logs until Ctrl+C | `journalctl --user -u nginx.service -f` |
| Show published ports | `podman port nginx` |

**Edit the original `.container` file.** The generator can overwrite changes made directly to the generated `.service` file.

For example, change `PublishPort=127.0.0.1:8080:80` to `PublishPort=127.0.0.1:8081:80` in `nginx.container`. Apply the edit and test the new port.

```bash
systemctl --user daemon-reload
systemctl --user restart nginx.service
curl -fsS http://127.0.0.1:8081/
```

## Run PostgreSQL with persistent storage

This optional example uses a new, empty volume and the official PostgreSQL **17** image. Its data directory is `/var/lib/postgresql/data`. Check the image documentation before changing major versions. PostgreSQL 18 and later use a different default volume layout.

### 1. Create a password secret

Run this once as the same user who will start the service. Enter a nonempty password at the prompt and keep it in your password manager.

```bash
(
  read -rsp "Database password: " db_password || exit 1
  printf '\n'
  [ -n "$db_password" ] || { echo "Password cannot be empty" >&2; exit 1; }
  printf '%s' "$db_password" | podman secret create postgres-password -
)
```

The subshell discards the temporary variable when it exits. The Quadlet will reference the secret by name, so the password stays out of the configuration file.

### 2. Define the volume and network

```bash
cat > "$quadlet_dir/database.volume" <<'EOF'
[Volume]
VolumeName=postgres-data
EOF

cat > "$quadlet_dir/backend.network" <<'EOF'
[Network]
NetworkName=backend
Driver=bridge
EOF
```

### 3. Define the database container

```bash
cat > "$quadlet_dir/postgres.container" <<'EOF'
[Unit]
Description=PostgreSQL 17 database

[Container]
Image=docker.io/library/postgres:17
ContainerName=postgres
Network=backend.network
Volume=database.volume:/var/lib/postgresql/data
Secret=postgres-password
Environment=POSTGRES_PASSWORD_FILE=/run/secrets/postgres-password
Environment=POSTGRES_DB=appdb
PublishPort=127.0.0.1:5432:5432

[Service]
Restart=always
RestartSec=10
TimeoutStartSec=300

[Install]
WantedBy=default.target
EOF
```

The references `database.volume` and `backend.network` tell Quadlet to prepare those resources before starting PostgreSQL. Their Podman names are `postgres-data` and `backend`. Podman mounts the password secret as a file, and the image reads it during initialization.

The image creates the database `appdb` and uses its default administrative role, `postgres`. Use a separate role with limited permissions for an application. Initialization settings apply only to an empty data directory. Changing the secret later does not reset an existing database password.

### 4. Start the database and verify readiness

```bash
systemctl --user daemon-reload
systemctl --user start postgres.service
podman exec postgres pg_isready -h 127.0.0.1 -U postgres -d appdb
```

The service can be running while PostgreSQL is still initializing. If needed, repeat the last command after a few seconds. Once it reports `accepting connections`, run a query.

```bash
podman exec postgres psql -U postgres -d appdb -c 'SELECT current_database();'
```

Expect `appdb`. The named volume keeps the data when the container is recreated. Maintain separate backups for data you need to recover.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `Unit nginx.service not found` | Confirm the filename ends in `.container`, check the directory, and run `systemctl --user daemon-reload`. Use the diagnostics below to find unsupported keys or syntax errors. |
| `Failed to connect to bus` | Log in directly as the intended user and check that their systemd user manager is running. Use the same account for Podman and `systemctl --user`. |
| Port already in use | Run `ss -ltn` to inspect listening ports. Change the host port, reload, and restart. |
| Startup times out | Try `podman pull docker.io/library/nginx:alpine` to check registry access. Review the journal for errors. |
| Service stops after logout | Check `loginctl show-user "$USER" -p Linger` and review the startup options above. |
| PostgreSQL cannot find the secret | Run `podman secret ls` as the account running the service and check the exact secret name. |

To diagnose a missing Nginx service, ask systemd to verify the generated unit. If the generator is installed at the path below, its dry run also shows how it interpreted your files.

```bash
systemd-analyze --user --generators=true verify nginx.service
/usr/lib/systemd/system-generators/podman-system-generator --user --dryrun
```

## Remove the examples

Stop only the services you created. Move their source files outside the Quadlet directory and reload systemd. These commands archive the definitions so you can restore them later. Run the directory setup again first if you opened a new shell.

```bash
archive_dir=$(mktemp -d "$HOME/quadlet-backup.XXXXXX")
printf 'Archive directory: %s\n' "$archive_dir"

systemctl --user stop nginx.service
mv -i "$quadlet_dir/nginx.container" "$archive_dir/"
```

If you also created the PostgreSQL example, run this block in the same shell.

```bash
systemctl --user stop postgres.service
mv -i "$quadlet_dir/postgres.container" "$quadlet_dir/database.volume" \
  "$quadlet_dir/backend.network" "$archive_dir/"
```

Finish by reloading systemd.

```bash
systemctl --user daemon-reload
```

These steps leave the database volume, Podman secret, network, and downloaded images in place. You can inspect them with `podman volume ls`, `podman secret ls`, `podman network ls`, and `podman images`.

## Reference

### Quadlet file types

Available types depend on your Podman version.

| Extension | Purpose |
| --- | --- |
| `.container` | Run one container. |
| `.volume` | Ensure a named volume exists. |
| `.network` | Create a network for containers or pods. |
| `.pod` | Create a pod that related containers can join. |
| `.image` | Pull and cache an image. |
| `.build` | Build an image from a Containerfile. |
| `.kube` | Run workloads described in Kubernetes YAML. |
| `.artifact` | Manage an OCI artifact. |

### Official documentation

- [Podman Quadlet syntax, search paths, dependencies, and diagnostics](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html)
- [Podman Quadlet management commands](https://docs.podman.io/en/latest/markdown/podman-quadlet.1.html)
- [Podman secret creation](https://docs.podman.io/en/latest/markdown/podman-secret-create.1.html)
- [systemd login sessions and lingering](https://www.freedesktop.org/software/systemd/man/latest/loginctl.html)
- [Official PostgreSQL image settings and volume layout](https://github.com/docker-library/docs/blob/master/postgres/README.md)
