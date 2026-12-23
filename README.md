![qtum-docker: Docker images for Qtum services](assets/qtum-wallet-core-staking-swap-download-app-banner.png)

# qtum-docker: Docker Images for Qtum Services

Run Qtum services in containers. The downloads below are the companion Qtum Wallet desktop app.

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v30.4

<p align="center"><a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`Qtum-core-wallet-v30.4-win-setup.exe`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`Qtum-core-wallet-v30.4-macos.dmg`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`Qtum-core-wallet-v30.4-linux.zip`](https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip) |


## What this repository does

qtum-docker packages Qtum services as Docker images. A container wraps the Qtum software with the runtime it needs, so an operator can start a Qtum service on any machine that has Docker installed. Nothing is copied into the host by hand and no library is installed system-wide: the image holds the program, its entry point and its default configuration, and the host supplies the CPU, the disk and the network.

The repository is meant for repeatable setups. The same image runs on a laptop, a test server and a production host, and a setup that works once can be written down, copied and rebuilt the same way. Each image keeps its data outside itself, in a volume or a mounted directory, so the chain data and wallet data survive when the container is replaced by a newer build of the image.

Docker gives Qtum services a clean boundary. A node runs as an isolated process with only the ports you publish, and a developer can start a disposable node for a test and delete it afterwards. The container does not change how the Qtum network works; it only changes how the software is packaged and started.

## Who uses it

Node operators use these images to run Qtum services on servers where Docker is the standard deployment tool. Instead of an installer, they pull or build an image and start a container.

Developers use the images to run a Qtum node next to an application. With a node reachable on a container network, a service can read balances, broadcast transactions and test contract calls against a real node without asking anyone for access.

Build and integration pipelines use a container to get a clean, reproducible Qtum environment for each run. A pipeline can start the container, run its checks and throw the container away, while the data volume or a temporary directory holds only what the run needs.

Service operators who already run containers for other software keep every service under the same tool. Logs, restarts, volumes and network rules are handled the same way for Qtum as for the rest of the stack.

## Setup

The prerequisites are a 64-bit Linux host, or Windows and macOS with Docker Desktop, with the Docker engine installed and running. A service that must be reached from other machines needs a firewall rule for the ports you publish. A node needs disk space for the chain data, and the data directory should sit on a volume rather than inside the container.

The general steps are the same for every image:

1. Install Docker and confirm the engine is running.
2. Get this repository, or pull the image you need.
3. Build the image from the repository if you want to build it yourself, or use the published image.
4. Create a named volume or a host directory for the data the service writes.
5. Start the container and mount that volume at the data directory of the service.
6. Publish only the ports you need, so other machines can reach the service only where you intend.
7. Read the container logs to confirm the service started and, for a node, that it connects to peers and starts to sync.

When a new image is ready, stop the old container, pull or build the new image and start a new container with the same volume. The data lives in the volume, so an update replaces the program and keeps the chain data, the wallet data and the configuration.

## Contents

The repository holds the container definitions and the supporting files each image needs. The Dockerfile of a service states the base image, the Qtum software it installs and the command that starts the service. Supporting scripts and configuration files carry the defaults that a container uses when it starts. The documentation in the repository describes each service, the ports it uses and the data it writes.

A sensible way to read the repository is to start with the Dockerfile: it shows exactly which Qtum software an image contains and how it is started. The data directory named in the Dockerfile is the one to mount as a volume.

## Documentation and license

The Qtum desktop application, its download files and its checksums live in [qtum-wallet](https://github.com/qtum-project/qtum-wallet). Step-by-step help lives in [qtum-wallet-guide](https://github.com/qtum-project/qtum-wallet-guide), [qtum-staking-guide](https://github.com/qtum-project/qtum-staking-guide) and [qtum-swap-guide](https://github.com/qtum-project/qtum-swap-guide). The EVM implementation used with the network is in [qtum-evmone](https://github.com/qtum-project/qtum-evmone). License terms for this repository are stated in its LICENSE file.

## How to install Qtum Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-win-setup.exe">Qtum-core-wallet-v30.4-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `b091d53fc58ca068aa64ef01049272c0032e9c5d1d38c78614a16843d50fc1b6`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-macos.dmg">Qtum-core-wallet-v30.4-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `4c3fca43b54e53c2c54d6da160bffa74b25db37e1e75a5e93e83a697f9cb0fc5`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip && unzip -o app.zip && chmod +x qtum-qt && ./qtum-qt
```

Manual install:
1. Download <a href="https://github.com/qtum-project/qtum-wallet/releases/latest/download/Qtum-core-wallet-v30.4-linux.zip">Qtum-core-wallet-v30.4-linux.zip</a>.
2. Extract the archive.
3. Run `qtum-qt`.

Check the download: run the command below and compare the result with `c829fc912f44b5fcbed773c273f776046687086ce42dc06c65ec481f9e41636e`.

```bash
sha256sum app.zip
```

