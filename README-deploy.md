# Dokploy Lavalink v4 Deployment

Repository: https://github.com/underscoregang/lavalink-v4 (default branch: develop)

The original repository has no Lavalink.jar (the .gitignore excludes JAR files) and no Dockerfile. This bundle provides a Dockerfile using the Lavalink 4.2.2 image. `application.yml` is a direct copy of the repo's configuration. The Compose environment overrides `application.yml` with the variables listed in `.env.example`:

| Variable | Default | Purpose |
| --- | --- | --- |
| `LAVALINK_PASSWORD` | (required) | Password your bot uses to connect |
| `YOUTUBE_PLUGIN_VERSION` | `f45bbb7a…` (commit hash) | youtube-plugin version |
| `YOUTUBE_PLUGIN_SNAPSHOT` | `true` | `true` for a commit-hash snapshot, `false` for a release version |
| `LAVASRC_PLUGIN_VERSION` | `4.8.3` | lavasrc-plugin version |
| `LAVASRC_PLUGIN_SNAPSHOT` | `false` | `true` for a snapshot build |
| `YOUTUBE_OAUTH_ENABLED` | `true` | Enable YouTube OAuth |
| `YOUTUBE_OAUTH_REFRESH_TOKEN` | empty | YouTube OAuth refresh token |
| `YOUTUBE_OAUTH_SKIP_INITIALIZATION` | `true` | Skip the OAuth device-code flow at startup |
| `SPOTIFY_ENABLED` | `false` | Enable the Spotify source |
| `SPOTIFY_CLIENT_ID` / `SPOTIFY_CLIENT_SECRET` | empty | Spotify app credentials |
| `SPOTIFY_COUNTRY_CODE` | `US` | Spotify market |
| `JAVA_TOOL_OPTIONS` | `-Xms256m -Xmx1g` | JVM memory |

Plugin downloads come from `maven.lavalink.dev/snapshots` when the snapshot flag is `true` and from `maven.lavalink.dev/releases` when it is `false`. Because the plugins are set from the environment, the `lavalink.plugins` list in `application.yml` is not used when deploying with Compose.

## Option 1: VPS clone and build

```bash
sudo mkdir -p /opt/peachy-lavalink && cd /opt/peachy-lavalink
git clone --branch develop https://github.com/underscoregang/lavalink-v4.git .
# Copy Dockerfile and compose.yaml from this bundle here.
cp .env.example .env
# Edit .env and choose a strong LAVALINK_PASSWORD
sudo docker compose build
sudo docker compose up -d
sudo docker compose logs -f --tail 100
```

If `.env.example` is not found, copy that file from the bundle too.

## Option 2: Dokploy Git Compose

Add Dockerfile and compose.yaml to your GitHub repository in a new branch / PR, then create a Docker Compose service in Dokploy with repository path `compose.yaml`; configure LAVALINK_PASSWORD in Dokploy Environment. Do not add `.env` to Git.

## Test

```bash
curl -H "Authorization: $LAVALINK_PASSWORD" http://127.0.0.1:2000/v4/info
```

This local curl works only if port 2000 is published to localhost; otherwise test inside a Docker container attached to the same network, or via an HTTPS domain configured to route to container port 2000.

## Notes

The official image's exact startup behavior, plugin compatibility, Java runtime, and runtime paths have not been verified by an actual Docker build in this environment. If `application.yml` is not read, inspect image startup logs, compare the image's working directory, and adjust the COPY destination. The original repo's plugin versions may not be compatible with every Lavalink runtime version. Do not open the LavaLink TCP port to the Internet; expose only through authenticated TLS proxy or an internal network.
