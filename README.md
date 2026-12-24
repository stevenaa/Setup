# FEDORA 45 DEVELOPMENT, NVIDIA/CUDA, PODMAN & KVM/VFIO SETUP GUIDE

1. SYSTEM UPDATE
--------------------------------------------------------------------------------
```
sudo dnf upgrade --refresh
sudo reboot

Verify:
  cat /etc/fedora-release
  uname -r
```

2. CORE BUILD TOOLS & CLI ESSENTIALS
--------------------------------------------------------------------------------
```
sudo dnf group install development-tools
sudo dnf install git gh curl wget htop neovim ripgrep fd-find bat unzip p7zip p7zip-plugins cmake

Verify:
  gcc --version
  git --version
```

3. GIT & GITHUB CLI
--------------------------------------------------------------------------------
```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
gh auth login

Verify:
  gh auth status
```

4. REPOSITORIES (FLATHUB & RPM FUSION)
--------------------------------------------------------------------------------
```
sudo flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

sudo dnf install \
  https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm \
  https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm

Verify:
  flatpak remotes
  dnf repolist
```

5. NVIDIA DRIVERS & CUDA TOOLKIT
--------------------------------------------------------------------------------
```
(Note: Secure Boot must be disabled, OR enroll an akmods MOK key first via
 mokutil --import /etc/pki/akmods/certs/public_key.der after running kmodgenca -a.)

Install driver from RPM Fusion:
  sudo dnf install akmod-nvidia xorg-x11-drv-nvidia-cuda

Wait 2-5 minutes for akmods to compile, then verify before rebooting:
  modinfo -F version nvidia

Reboot:
  sudo reboot

Verify driver:
  nvidia-smi

Install CUDA Toolkit (without the conflicting driver metapackage):
  sudo dnf config-manager addrepo --from-repofile=https://developer.download.nvidia.com/compute/cuda/repos/fedora44/x86_64/cuda-fedora44.repo
  sudo dnf install kernel-devel-matched kernel-headers
  sudo dnf install cuda-toolkit

Configure environment variables:
sudo tee /etc/profile.d/cuda.sh <<'EOF'
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
EOF
source /etc/profile.d/cuda.sh

Verify:
  nvcc --version

(If nvcc complains about a newer GCC on Fedora 45, pass:
 -allow-unsupported-compiler or export NVCC_PREPEND_FLAGS="-allow-unsupported-compiler")
```

6. MISE
--------------------------------------------------------------------------------
````
curl https://mise.run | sh
echo 'eval "$(~/.local/bin/mise activate bash)"' >> ~/.bashrc
```

7. UV
--------------------------------------------------------------------------------
```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

8. RUST
--------------------------------------------------------------------------------
```
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

9. CODE
--------------------------------------------------------------------------------
```
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'
sudo dnf install code
```