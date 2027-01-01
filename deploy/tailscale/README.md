# Private single-user LearnHarness

This deployment trusts Tailscale Serve on the Docker host to set the login
header. Only use it on a trusted host. Local processes can impersonate a user
on the loopback port. Never publish that port externally or use Funnel.
The browser shares one workspace and one provider account across devices.
Desktop IPC features such as opening a local path are unavailable.

Build in a clean Linux checkout matching the server CPU, using Node 24+.
Keep credentials and existing data outside the source and runtime trees.

```sh
ELECTRON_SKIP_BINARY_DOWNLOAD=1 npm ci
npm run plugins:setup
npm run build
node scripts/build-server.mjs
mkdir -p .next/standalone/.next/cache
ssh server 'mkdir -p -m 700 learnharness/runtime learnharness/state'
rsync -az .next/standalone/ server:learnharness/runtime/
rsync -az deploy/tailscale/{compose.yaml,gateway.conf.template} server:learnharness/
```

On the host, ensure state is writable by UID 1000. In ~/learnharness/.env
set LH_HOST to the machine's Tailscale DNS name without a port, and LH_LOGIN
to the exact Tailscale login of the owner. Choose an unused HTTPS port.

```sh
cd ~/learnharness
docker compose up -d
sudo tailscale serve --bg --https=10063 http://127.0.0.1:18562
```

Check the HTTPS URL from the owner's device. A request to the loopback port
without identity should return 403. Configure API keys via Settings.
Back up state privately, including auth.json. To update, stop the app,
swap runtime for a fresh build and recreate the containers. To disable access
run `sudo tailscale serve --https=10063 off` and `docker compose down`.
