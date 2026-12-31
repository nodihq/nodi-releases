# Nodi

Nodi connects your own devices directly, with no central server. Run it on each device, pair
them, and choose what each one may do on the others.

Download the file for your device from [Releases](https://github.com/nodihq/nodi-releases/releases).

## Install

### Windows

Run the installer and accept the administrator prompt. It is unsigned, so Windows may warn you.
Nodi starts and opens the control panel. Open a new terminal to use the `nodi` command.

### Linux and macOS

Open a terminal in the download directory. Use the name of the file you downloaded.

```sh
unzip nodi-0.1.1-linux-amd64.zip
mkdir -p "$HOME/.local/bin"
mv nodi "$HOME/.local/bin/nodi"
export PATH="$HOME/.local/bin:$PATH"
nodi start
```

To use `nodi` in new terminals, add the `export` line to `~/.bashrc` or `~/.zshrc`. The program is
unsigned, so macOS may block it.

## Connect your devices

On the first device:

```sh
nodi init
nodi invite
```

On each other device, run the `nodi join` command that `nodi invite` prints. A pairing code works for
one device, so run `nodi invite` again for the next one.

Devices need to reach each other on port 20080, UDP and TCP. If one cannot join, allow that port in its
firewall.

Open the control panel with `nodi panel`. Run `nodi help` to see all commands.

## Update

When a new version is available, open **Devices** in the control panel and choose **Upgrade Nodi**, or
run `nodi upgrade`. The other devices follow one at a time.

Version 0.1.0 cannot do this. On each device, run the new installer on Windows. On Linux and macOS,
unzip the new file, replace the old program and run `nodi start`.
