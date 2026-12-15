Let me verify the current specifics here too — particularly whether Debian 13's installer uses the newer sources format, since that changes how you'd actually enable `contrib`/`non-free-firmware`.Here's the full sequence — this one has a couple of Debian-13-specific gotchas worth flagging as I go, so I've kept notes inline rather than just dumping commands.

**1. Enable `contrib`, `non-free`, and `non-free-firmware`**

Debian 13 installs can land on either the classic `/etc/apt/sources.list` or the newer `/etc/apt/sources.list.d/debian.sources` format depending on how you installed — check which one you actually have before editing:

```bash
ls /etc/apt/sources.list.d/debian.sources 2>/dev/null && echo "using DEB822 format" || echo "using classic sources.list"
```

**If classic `sources.list`:**
```bash
sudo sed -i 's/main$/main contrib non-free non-free-firmware/; s/main contrib$/main contrib non-free non-free-firmware/' /etc/apt/sources.list
cat /etc/apt/sources.list   # confirm it actually applied before moving on
```

**If DEB822 format (`debian.sources`):** open it and change the `Components:` line to include all four:
```bash
sudo sed -i 's/^Components: .*/Components: main contrib non-free non-free-firmware/' /etc/apt/sources.list.d/debian.sources
```

Then either way:
```bash
sudo apt update
```

**2. Kernel headers first — this one actually matters on Trixie specifically**

Debian 13's 6.12 LTS kernel needs headers present *before* the driver installs, or DKMS fails to build the kernel module silently-ish. Don't skip this:

```bash
sudo apt install -y linux-headers-$(uname -r) build-essential dkms nvidia-detect
nvidia-detect   # confirms your GPU and recommends the right driver package
```

**3. Install the driver, then reboot**

```bash
sudo apt install -y nvidia-driver
sudo reboot
```

After it comes back up, confirm on the host before touching Docker at all:
```bash
nvidia-smi   # should show the GTX 1080
```

**4. NVIDIA Container Toolkit**

```bash
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | \
  sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

sudo apt update
sudo apt install -y nvidia-container-toolkit

# Wire it into Docker and restart
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

**5. Validate — the actual Phase 1 acceptance criterion**

```bash
docker run --rm --gpus all nvidia/cuda:12.4.1-base-ubuntu22.04 nvidia-smi
```

This should print the same GPU info as the bare-metal `nvidia-smi` did in step 3. If it doesn't — the most common cause at this point is forgetting the `systemctl restart docker` after `nvidia-ctk runtime configure`.

Once that works, Phase 1's acceptance criteria are all met (Portainer's UI loading, GPU passthrough, empty compose stack) and you're ready for Phase 2.