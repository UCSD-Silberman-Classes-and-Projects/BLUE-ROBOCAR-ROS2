# <div align="center">Quick Start</div>

This guide takes you from a fresh Jetson to a working rover in a Docker container. Run every command from the repo folder. Commands in **host** blocks run in a normal Jetson terminal, and commands in **container** blocks run inside the container.

There are two ways to get the container image. Pick one in step 2:

| | **A. Pull** (recommended) | **B. Build** |
|---|---|---|
| What it does | Downloads a ready-made image from GitHub | Builds the image on the Jetson from `docker/Dockerfile` |
| Time | A few minutes | Much longer (it compiles the Livox SDK and the C++ packages) |
| Use it when | The defaults fit your Jetson | `id -u` or `id -g` isn't `1000`, you can't download from `ghcr.io`, or you changed `docker/Dockerfile` |

---

## 0. One-time Jetson setup (host)

Skip this if someone already set up this Jetson. You need JetPack 7.2 installed.

```bash
# Docker + NVIDIA runtime
sudo apt update && sudo apt install -y nvidia-container curl
docker --version || curl -fsSL https://get.docker.com | sh
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl daemon-reload && sudo systemctl restart docker
sudo usermod -aG docker $USER        # then log out and back in
```

Then set up the LiDAR's Ethernet link: run the `nmcli` commands in [reproduction.md §6](reproduction.md#6-livox-mid-360--network-setup-and-sdk). They give the Jetson the static address `192.168.1.50`.

Full details: [docker.md §1](docker.md#1-host-setup-once-on-the-jetson).

## 1. Clone the repo (host)

```bash
git clone --recurse-submodules https://github.com/UCSD-Silberman-Classes-and-Projects/BLUE-ROBOCAR-ROS2.git
cd BLUE-ROBOCAR-ROS2

# once per Jetson: device rules for the VESC, OAK-D and gamepad
sudo cp udev/99-rover.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger
```

Check your IDs with `id -u` and `id -g`. If both print `1000`, you can use option A. If either one doesn't, use option B.

## 2. Get the image (host)

### Option A: Pull

```bash
docker/dev.sh pull
```

If you get `denied` or `unauthorized`, the image is private. Log in first with a GitHub token that has `read:packages`, then pull again:

```bash
echo <token> | docker login ghcr.io -u <github-username> --password-stdin
```

### Option B: Build

```bash
cp docker/.env.example docker/.env
echo "ROVER_IMAGE=rover:jazzy" >> docker/.env     # use your own build, not the GitHub image
docker/dev.sh build
```

If `id -u` or `id -g` isn't `1000`, open `docker/.env` and set `USER_UID` and `USER_GID` to your numbers before you build.

Run `docker/dev.sh build` again whenever `docker/Dockerfile` changes.

## 3. Start the container and enter it (host)

```bash
docker/dev.sh up
docker/dev.sh shell
```

The prompt changes to `rover@<hostname>:/opt/rover-dev$`. You're now inside the container, and this repo is mounted there. Files you edit on the Jetson or in the container are the same files.

## 4. Build the workspace (container)

```bash
scripts/build.sh
exit                  # leave, then re-enter so the new build is picked up
```

```bash
docker/dev.sh shell   # (host)
```

## 5. Test the hardware (container)

```bash
scripts/sensors.sh             # LiDAR + camera, checks that each topic is publishing
scripts/teleop.sh              # drive with the keyboard (add --joy for the F710 gamepad)
scripts/bringup.sh --teleop    # everything at once
```

Press `Ctrl+C` to stop any of them. Put the rover on a stand before you drive it for the first time. [ros2_testing.md](ros2_testing.md) lists what each test should show.

---

## Everyday use

```bash
docker/dev.sh up         # (host) start the container; does nothing if it's running
docker/dev.sh shell      # (host) open a shell; run it again for a second terminal
docker/dev.sh down       # (host) stop it when you're done; your logins are kept
```

| You changed... | Do this |
|---|---|
| Python, launch or YAML files | Nothing; just relaunch |
| C++ code, or added a file or package | `scripts/build.sh` in the container |
| `docker/Dockerfile` | Option A: `docker/dev.sh pull` after the GitHub build finishes. Option B: `docker/dev.sh build`. Then `docker/dev.sh down && docker/dev.sh up` |

## If something goes wrong

| Problem | Fix |
|---|---|
| `permission denied` talking to Docker | You're not in the `docker` group yet: log out and back in after `usermod` (step 0) |
| `rover-dev isn't running` | Run `docker/dev.sh up` first |
| Files in the repo are owned by root or another user | Your IDs aren't `1000`: use option B with `USER_UID`/`USER_GID` set, then run `docker/dev.sh down && docker/dev.sh up` |
| No LiDAR data | Check the network link from step 0, then see [ros2_testing.md](ros2_testing.md#no-scan-or-livoxlidar-from-the-livox) |
| Camera or VESC not found | Check that the udev rules are installed (step 1) and unplug and replug the device |

More: [docker.md](docker.md) covers logins (GitHub, Claude Code), sharing a Jetson with other students, VS Code and RViz.
