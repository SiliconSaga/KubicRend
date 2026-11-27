# Operational notes

Facts about the Rend server under Wine that the code alone does not explain. The design rationale is in [plans/2026-07-10-kubicrend-three-flavor-design.md](plans/2026-07-10-kubicrend-three-flavor-design.md).

## The Wine crash is OpenSSL, not Wine

The game's bundled OpenSSL 1.0.2h SEH-faults under Wine on recent Intel CPUs at the first real TLS call, which is index registration. `OPENSSL_ia32cap=~0x20000000` masks the offending CPU-feature bit and is baked into the image `ENV`. Clients on the same CPUs need the same mask.

## Index registration

The server expects a lowercase `{success, id, shard, publicKey}` response from `/register`. The legacy RendRevival `main.js` emulator returns uppercase keys, so registration soft-fails and the server retries every 20 seconds. The handshake an index server must implement:

1. `/register`
2. `PUT /update/<uid>`
3. `POST /auth`
4. `GET /list`

## Ports

- **UDP 7777** is the game port and honours `Port=`.
- **14001** is a beacon that binds early. **15000** (`BeaconPort=`) binds late, on a second net driver; check for it only once the server is fully up.

## Config is pak-baked

The `Saved/Config/WindowsServer/*.ini` files are empty stubs; the real defaults, including the login endpoint, are compiled into the paks. Editing those files cannot repoint the server, which is why the endpoint rides the modified DLL and `Authentication.ini`. The clean launch knobs are `-userdir`, `-multihome` and `-maxplayerslots`.

EAC on and `-NoEAC` both boot under Wine 11; the modified DLL still requires `-NoEAC`.

## Building the image

- The dedicated server is Steam app **550790**, pulled anonymously with `+@sSteamCmdForcePlatformType windows` before `+login`.
- SteamCMD needs a warmup pass. It self-updates and restarts mid-run, which drops the platform flag. Its tarball also lacks the exec bit for non-root users, and it self-updates into its own directory, so that directory must stay writable by whoever runs it.
- The `scottyhardy/docker-wine` base works where a clean Debian base lacked runtime libraries.
- The entrypoint must `wineboot --init` first, must not exec `xvfb-run` as PID 1, and must `cd` to the Win64 binary directory before launch.

## Logs

UE's `-log` writes to `Saved/Logs/Otherlands.log` under `-userdir`, not to stdout. Read the game's log from that file.
