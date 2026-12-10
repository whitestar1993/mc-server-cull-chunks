# CLAUDE.md

## Project goal

Run **MCA Selector** (https://github.com/Querz/mcaselector), a JavaFX desktop app for
deleting or exporting chunks and regions from a Minecraft Java world, **on the
remote Ubuntu server that holds the world**. You use it from a web browser over
Tailscale. The world is about 20 GB, and copying it down and back up over the slow
link takes hours, so the world never leaves the server.

Deliverable: **one `docker-compose.yml`** that contains everything. On the server
the user runs `docker compose up -d`, opens `http://<tailscale-host>:5800`, and
edits the mounted world.

## Hard requirements

- **Everything lives in the compose file.** Don't add a separate `Dockerfile`, a
  script, or any other file the user must copy to the server. Put the image build
  inline with `build.dockerfile_inline` (needs Docker Compose v2.17 or newer). Small
  helper files the image needs, such as `startapp.sh`, are written with the
  Dockerfile-native `COPY <<'EOF'` heredoc syntax (BuildKit).
- **No shell `$` variables inside `dockerfile_inline`.** Compose interpolates the
  inline Dockerfile, and some versions (seen with v5.7) interpolate it a second time
  at build time. That breaks `$$` escaping, so `$$m` became an empty string.
  Rules:
  - For versions, use only Compose variables with defaults, such as
    `${MCASELECTOR_VERSION:-2.9}`. They resolve to a literal on the first pass.
  - Pass JVM options through `JDK_JAVA_OPTIONS`, which the `java` launcher reads
    itself.
  - Use backticks with `sed` and `xargs` instead of shell variables (see the JavaFX
    download step).
- **The world is a volume mount** set when the stack starts, for example
  `${WORLD_DIR:-./world}:/world`. Don't copy the world into the image.
- **Browser access over plain HTTP** on the Tailscale network. TLS is not needed.
- **The MCA Selector GitHub repo is public.** Download the release jar at build time
  from `https://github.com/Querz/mcaselector/releases/download/<ver>/mcaselector-<ver>.jar`.

## Key technical facts (checked against the source at tag 2.9)

- Latest tag at the time of writing: **2.9**. Pin it with a build arg, for example
  `MCASELECTOR_VERSION=2.9`, so it can be changed in one place.
- **Needs Java 21** (`sourceCompatibility = VERSION_21`).
- **The release jar does NOT include JavaFX** (the shadowJar excludes `javafx.*`).
  The runtime must provide JavaFX 21 (`javafx.controls`, `javafx.swing`). The
  simplest way is a JDK/JRE that bundles JavaFX:
  - BellSoft **Liberica JRE 21 "Full"** (includes JavaFX), or
  - Azul **Zulu 21 JRE-FX**.
  Debian or Ubuntu `openjfx` packages are usually the wrong version. Avoid them.
- Main class: `net.querz.mcaselector.Main`. Start it with `java -jar mcaselector-<ver>.jar`.
- Config and cache paths on Linux (from `config/Config.java`):
  - cache: `$XDG_CACHE_HOME/mcaselector`, else `~/.cache/mcaselector`
  - logs: `$XDG_DATA_HOME/mcaselector/log`, else `~/.local/share/mcaselector/log`
  - settings, overlays and default world config: `$XDG_CONFIG_HOME/mcaselector/*.json`,
    else `~/.mcaselector`

  Point HOME and the XDG variables at a persistent `/config` volume so settings and
  the tile cache survive container restarts. The tile cache for a 20 GB world can
  get large.
- There is no GPU in the container, so JavaFX must use software rendering. Pass
  `-Dprism.order=sw`, and add `-Dprism.verbose=true` when debugging.
- Set heap size with a variable, for example `JAVA_OPTS=-Xmx4g`. Large worlds benefit
  from more memory.

## Implemented architecture (see `docker-compose.yml`)

Base image `jlesage/baseimage-gui:debian-12-v4`. Java comes from
`COPY --from=eclipse-temurin:21-jdk /opt/java/openjdk`. Use the **JDK** image,
not `21-jre`: the JRE image is trimmed and lacks `jdk.unsupported.desktop`, which
`javafx.swing` requires ("FindException: Module jdk.unsupported.desktop not found"). JavaFX 21 module jars
(`base`, `graphics`, `controls` and `swing`, with the `linux` or `linux-aarch64`
classifier picked by `uname -m`) come from Maven Central, and the app runs with
`--module-path /opt/javafx --add-modules javafx.controls,javafx.swing`. Liberica and
Zulu were not used because their download hosts are not reachable from the dev
sandbox. Temurin plus Maven Central gives the same result.

What was verified in the dev sandbox:
- The JavaFX and MCA Selector URLs download.
- MCA Selector 2.9 runs with Java 21 and those module jars.
- The GUI renders under Xvfb with `-Dprism.order=sw`.
- With the XDG variables set, settings, cache and logs go under the chosen
  directories.

Window behaviour: the base image's Openbox config (`/opt/base/etc/openbox/rc.xml.template`,
rule `%MAIN_APP_WINDOW_MATCH_CRITERIAS%`) maximizes the main window with no title bar
when it first appears. Opening a world (`DialogHelper.setWorld`, which shows a
transparent, application-modal `ProgressDialog`) takes MCA Selector out of the
maximized state, and it shrinks to its default 800x600. This was reproduced against
the real base image. The compose file switches that rule to `<decor>yes</decor>`, so
the user can re-maximize with the title bar's maximize button or a double-click. This
was verified: after the click the window is back to full screen size.

The full `docker compose build` could not finish in the sandbox: `deb.debian.org` is
blocked there, and Docker Hub rate-limits it. Inside the sandbox only, a test build
needs `--network host` and the proxy CA injected. Never put that in the compose file.

## Original design notes

Use **`jlesage/baseimage-gui`** (Debian 12 or Ubuntu variant, v4). It gives you
Xvfb, a window manager, a VNC server, a noVNC web UI on port **5800** (raw VNC on
5900), `USER_ID`/`GROUP_ID` mapping, and a `/config` volume. The app is launched by
`/startapp.sh`. Useful environment variables include `USER_ID`, `GROUP_ID`,
`DISPLAY_WIDTH`, `DISPLAY_HEIGHT`, `WEB_AUTHENTICATION`, `VNC_PASSWORD`, `TZ`,
`KEEP_APP_RUNNING` and `DARK_MODE`. The image also sets the app name with
`set-cont-env APP_NAME`.

An alternative is `lscr.io/linuxserver/baseimage-kasmvnc` (port 3000, `PUID`/`PGID`,
autostart file). Use jlesage unless there is a reason not to.

Outline of the inline Dockerfile:
1. `FROM jlesage/baseimage-gui:debian-12-v4`
2. Install `curl`, `ca-certificates` and fonts (`fonts-dejavu`), plus the X and GTK
   libraries that JavaFX needs (`libgtk-3-0`, `libgl1`, `libxtst6`, `libxxf86vm1`,
   and similar).
3. Download and unpack Liberica JRE 21 Full (or Zulu FX) into `/opt/java`.
4. Download `mcaselector-${MCASELECTOR_VERSION}.jar` into `/opt/mcaselector/`.
5. Write `/startapp.sh`:
   `exec /opt/java/bin/java $JAVA_OPTS -Dprism.order=sw -jar /opt/mcaselector/mcaselector.jar`
   with `HOME=/config`.
6. `set-cont-env APP_NAME "MCA Selector"`.

Compose service outline:
- `build: { context: ., dockerfile_inline: | ... , args: { MCASELECTOR_VERSION: "2.9" } }`
- `ports: ["${BIND_ADDR:-0.0.0.0}:5800:5800"]`. Optionally bind only to the
  server's Tailscale IP (100.x.y.z) so the UI is not reachable on the public interface.
- `volumes: ["${WORLD_DIR}:/world", "mcaselector-config:/config"]`
- `environment: USER_ID / GROUP_ID` set to the owner of the world files (often the
  Minecraft server user), so edits keep the right ownership.
- `restart: "no"` or `unless-stopped`. It's a tool you spin up when needed, not a
  permanent service.

## Safety notes (put these in the user-facing README too)

- **Stop the Minecraft server before editing.** If the server writes region files
  while MCA Selector deletes chunks, the world gets corrupted. Don't run both against
  the same world at the same time.
- **Back up first**, for example `cp -a` or `rsync` to another directory on the
  same server. This is a local copy, so it's fast.
- Mount the **world directory**, the one containing `level.dat`, `region/`,
  `entities/` and `poi/`. In MCA Selector open `/world` with File → Open World. For
  the Nether and End, open `/world/DIM-1` or `/world/DIM1`, or choose the dimension
  in the dialog.
- The web UI has no authentication by default. Turn on `WEB_AUTHENTICATION` or
  `VNC_PASSWORD`, or bind only to the Tailscale interface.

## Verification checklist

- `docker compose config` parses, which also checks the `dockerfile_inline` syntax.
- `docker compose build` succeeds. The JRE and jar downloads work.
- The container starts, `http://localhost:5800` shows the noVNC page, and the MCA
  Selector window appears without JavaFX errors in `docker compose logs`.
- Opening a test world under `/world` renders tiles, and deleting a chunk changes the
  files on the host with the correct UID and GID.

## Repo conventions

- Develop on branch `claude/exciting-hopper-5gllbo`. Don't open PRs unless asked.
- Keep the repo minimal: `docker-compose.yml`, `README.md` (user instructions) and
  this file. An `.env.example` is fine as documentation, but the stack must work
  without it (use defaults in `${VAR:-default}`).
