# BLOOPS

A top-down survival game. Forage, craft, build and fight across an endless
world, alone or with friends. You start on a dry beach in Elmtown, and night is
dark and cold.

Website: <https://erts57.dev/bloops/>

## Download

| What             | For           | File                                                                                                                        |
| ---------------- | ------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Game             | Windows (x64) | [BLOOPS-setup-windows.exe](https://github.com/Erts57/BLOOPS-Releases/releases/latest/download/BLOOPS-setup-windows.exe)     |
| Dedicated server | Windows (x64) | [bloops-server-windows.zip](https://github.com/Erts57/BLOOPS-Releases/releases/latest/download/bloops-server-windows.zip)   |
| Dedicated server | Linux (x64)   | [bloops-server-linux.tar.gz](https://github.com/Erts57/BLOOPS-Releases/releases/latest/download/bloops-server-linux.tar.gz) |

Older versions are on the [Releases](https://github.com/Erts57/BLOOPS-Releases/releases) page.
See the [changelog](CHANGELOG.md) for what changed.

## Install the game

Run the installer. Windows may show a "Windows protected your PC" warning
because the installer isn't code-signed yet: choose **More info**, then **Run
anyway**.

## Run a server

Each server download is one program and a `world` folder. No install and no
Node.js are needed.

- **Windows:** unzip, then run `bloops-server.exe`.
- **Linux:** `tar xzf bloops-server-linux.tar.gz`, then
  `cd BLOOPS-Server && chmod +x bloops-server && ./bloops-server world`.

It creates the world on first run and saves into `world/`. Type `help` in its
window for commands, and `stop` to save and quit. Open UDP port 7777 so friends
can join from **Multiplayer → Join** with your address and port. A short README
is inside each download.

## License

See [LICENSE](LICENSE). The game is free to download and play, and to host
servers for others. It is not open source.
