# Enshrouded on Pterodactyl (GE-Proton 11)

Image: `ghcr.io/jadesycodes/enshrouded-proton:ge11`
Built from Ptero-Eggs/yolks `steamcmd/proton` (GE-Proton 11-16).

## Startup command for Pterodactyl.io Enshrouded game server
```
mkdir -p .steam/sdk32 .steam/sdk64; cp -f steamcmd/linux32/steamclient.so .steam/sdk32/; cp -f steamcmd/linux64/steamclient.so .steam/sdk64/; rm ./logs/enshrouded_server.log; proton run ./enshrouded_server.exe & ENS_PID=$! ; tail -c0 -F ./logs/enshrouded_server.log --pid=$ENS_PID
```

## Why
Enshrouded 1.0 needs SteamUtils011. Fix needed both GE-Proton 11 (image)
and a fresh steamclient.so copied from SteamCMD on each start (startup command).

## Egg Location
See:  github.com/users/jadesycodes/packages/container/package/enshrouded-proton
