# 🟢 Linux & Sysadmin Power Guide • Fedora 44 KDE, Bash & Kernel Tuning

Guia completo de pós-instalação, otimização extrema de performance, repositórios, gaming e ferramentas de produtividade para Fedora Linux com KDE Plasma 6.

---

## ⚡ 1. Otimização do Gerenciador de Pacotes DNF

Acelere drasticamente o download de pacotes habilitando conexões paralelas e o espelho mais rápido:

```bash
# Configura downloads paralelos e fastestmirror
echo -e "max_parallel_downloads=10\nfastestmirror=True\ndefaultyes=True" | sudo tee -a /etc/dnf/dnf.conf

# Atualização inicial com sincronização de metadados
sudo dnf upgrade --refresh -y
```

---

## 🌐 2. Idioma Completo (pt-BR) & Dual-Boot Clock Fix

```bash
# Pacotes de linguagem e dicionário ABNT2
sudo dnf -y install langpacks-pt_BR hunspell-br
localectl set-locale LANG=pt_BR.UTF-8

# Corrigir discrepância de relógio entre Windows e Linux em Dual-Boot:
sudo timedatectl set-local-rtc 1 --adjust-system-clock
```

---

## 🚀 3. Repositórios RPM Fusion & Codecs Multimídia

Essenciais para reprodução de áudio, vídeo sem travamento e aceleração por hardware:

```bash
# Repositórios RPM Fusion (Free e Non-Free)
sudo dnf install -y \
  https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm \
  https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm

sudo dnf update @core -y
sudo dnf install -y rpmfusion-*-appstream-data

# Substituir o ffmpeg padrão pelo ffmpeg completo com todos os codecs:
sudo dnf swap ffmpeg-free ffmpeg --allowerasing -y

# Codecs GStreamer e OpenH264
sudo dnf install -y --setopt="install_weak_deps=False" \
  gstreamer1-plugins-good \
  gstreamer1-plugins-bad-free \
  gstreamer1-plugins-bad-freeworld \
  gstreamer1-plugins-ugly \
  gstreamer1-plugins-ugly-free \
  gstreamer1-plugin-openh264 \
  gstreamer1-plugin-libav

sudo dnf config-manager setopt fedora-cisco-openh264.enabled=1
```

---

## 🎮 4. Configuração para Jogos de Alta Performance (Gaming)

```bash
# Drivers Vulkan completos e bibliotecas de 32-bit (Wine/Steam/Proton)
sudo dnf install -y vulkan-tools mesa-vulkan-drivers mesa-vulkan-drivers.i686 libva.i686 mesa-dri-drivers.i686

# Steam Oficial e regras de dispositivos para Controles (PlayStation, Xbox, Switch)
sudo dnf install -y steam steam-devices

# Gamemode da Feral Interactive para boost de prioridade na CPU
sudo dnf install -y gamemode
```

---

## 📦 5. Flatpak, Flathub & Apps Essenciais

```bash
# Habilita o repositório Flathub nativo
flatpak remote-add --if-not-exists flathub https://flathub.org/repo/flathub.flatpakrepo

# Suporte ao Flatpak na loja Discover do KDE
sudo dnf install -y flatpak plasma-discover-flatpak

# Instalação de apps recomendados
flatpak install flathub -y \
  com.github.tchx84.Flatseal \
  com.github.wwmm.easyeffects \
  org.videolan.VLC \
  com.obsproject.Studio
```

---

## 🧹 6. Limpeza e Manutenção do Sistema

```bash
# Limpeza de cache de pacotes e dependências órfãs
sudo dnf clean all
sudo dnf autoremove -y
flatpak uninstall --unused -y

# Atualizar firmwares de dispositivos e BIOS
fwupdmgr refresh --force
fwupdmgr update -y
```
