# Smash Manukees match server

The GitHub Pages site is static, so it cannot run a matchmaking server itself. This Colyseus service handles random queues, passphrase rooms, player rosters, and WebSocket game messages. Deploy this folder as a Node.js service, then enter its HTTPS URL in the game's Settings. Colyseus upgrades HTTPS to secure WebSockets automatically.

## Run locally

Requires Node.js 22 or later.

```powershell
cd server
npm install
npm start
```

The local endpoint is `http://localhost:2567`; its health check is `http://localhost:2567/health`.

## Deploy

Deploy this directory (`server/`) as a Node.js web service on a host that supports persistent WebSocket connections. Use `npm install` as the build command and `npm start` as the start command. The service reads the host-provided `PORT` variable. Once the host gives you its HTTPS URL, enter that URL under **設定 → 対戦サーバー** on each device.

The client and server must both be updated. The game page remains on GitHub Pages; the Colyseus server runs separately.
