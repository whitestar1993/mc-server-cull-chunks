# mc-server-cull-chunks

Run [MCA Selector](https://github.com/Querz/mcaselector) on the server that holds
your Minecraft world and use it from your web browser. You don't have to download
or upload the world.

Everything needed is in `docker-compose.yml`. It builds an image with:
- Java 21 (Eclipse Temurin)
- JavaFX 21
- the MCA Selector release jar
- a web-based desktop (noVNC), shown on port **5800**

## Requirements

- Docker with Docker Compose **v2.17 or newer**. Check with `docker compose version`.
- About 1 GB of disk for the image. The tile cache grows with the world.

## Before you start

1. **Stop the Minecraft server.** Don't edit a world while the server is running:
   both programs writing region files at the same time corrupts the world.
2. **Back up the world.** It's a local copy, so it's quick:
   ```bash
   cp -a /srv/minecraft/world /srv/minecraft/world-backup-$(date +%F)
   ```
3. Find who owns the world files, so the container writes files with the same
   owner:
   ```bash
   stat -c '%u %g' /srv/minecraft/world      # e.g. "1000 1000"
   ```

## Run it

Put `docker-compose.yml` anywhere on the server, for example `~/mcaselector/`.
Then run:

```bash
cd ~/mcaselector
WORLD_DIR=/srv/minecraft/world USER_ID=1000 GROUP_ID=1000 \
  docker compose up -d --build
```

Open **`http://<server>:5800`** in your browser. Use the Tailscale name or IP, or
any other address of the server. MCA Selector opens on the page.

In MCA Selector, choose **File → Open World** and select `/world`. Select chunks or
regions, then delete or export them. Changes are written directly to the world on
the server.

When you're done:

```bash
docker compose down        # keeps settings and the tile cache (named volume)
docker compose down -v     # also deletes settings and the tile cache
```

Then start the Minecraft server again.

## Settings

Pass these as environment variables on the command line, or put them in a `.env`
file next to `docker-compose.yml`. Nothing is required except `WORLD_DIR`, which
defaults to `./world`.

| Variable              | Default          | What it does                                                    |
|-----------------------|------------------|-----------------------------------------------------------------|
| `WORLD_DIR`           | `./world`        | World folder on the host (contains `level.dat`). Mounted at `/world`. |
| `USER_ID` / `GROUP_ID`| `1000` / `1000`  | User the app runs as. Match the owner of the world files.       |
| `JAVA_OPTS`           | `-Xmx4g`         | JVM options. Raise the heap (e.g. `-Xmx8g`) for big worlds.     |
| `WEB_PORT`            | `5800`           | Port for the browser UI on the host.                            |
| `VNC_PASSWORD`        | *(empty)*        | Set to require a password on the web UI.                        |
| `DISPLAY_WIDTH/HEIGHT`| `1920` / `1080`  | Size of the virtual desktop.                                    |
| `DARK_MODE`           | `0`              | `1` for a dark web UI frame.                                    |
| `TZ`                  | `Etc/UTC`        | Time zone.                                                      |
| `MCASELECTOR_VERSION` | `2.9`            | MCA Selector release to install. Rebuild with `--build` after changing it. |
| `JAVAFX_VERSION`      | `21.0.13`        | JavaFX 21 release from Maven Central.                           |

Example `.env`:

```env
WORLD_DIR=/srv/minecraft/world
USER_ID=1000
GROUP_ID=1000
JAVA_OPTS=-Xmx8g
VNC_PASSWORD=change-me
```

## Notes

- The web UI listens on all of the server's interfaces. By default anyone who can
  reach port 5800 can edit the world. If the server is reachable from the internet,
  set `VNC_PASSWORD` or block the port in the firewall.
- To open the Nether or the End, open `/world/DIM-1` or `/world/DIM1`, or choose the
  dimension in the open-world dialog. This depends on the world layout.
- After you open a world, MCA Selector's window shrinks to a smaller size. That
  comes from MCA Selector itself. Click the **maximize** button at the top right of
  its title bar, or double-click the title bar, to make it fill the browser again.
- Works on `amd64` and `arm64` servers.
- Logs: `docker compose logs -f`.
