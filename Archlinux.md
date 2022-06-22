# Archlinux

## Installation

1. Follow the official [installation guide](https://wiki.archlinux.org/title/Installation_guide)
1. Setup network
   - create network config (https://wiki.archlinux.org/title/systemd-networkd#Wired_adapter_using_DHCP)
   ```ini
   ; /etc/systemd/network/20-wired.network
   ; ---
   [Match]
   Name=eth0 ; check with ip addr
   
   [Network]
   DHCP=yes
   ```
   - enable network services
   ```sh
   systemct enable systemd-networkd.service
   systemct enable systemd-resolved.service
   ```

1. Follow [General Recommendations](https://wiki.archlinux.org/title/General_recommendations):
   - Create user (https://wiki.archlinux.org/title/Users_and_groups#User_management)
   ```sh
   username="<Username>"
   useradd -m -s /bin/bash "$username"
   passwd "$username"
   ```

1. ```sh
   pacman -S sudo
   EDITOR=vim visudo # uncommend %wheel ALL=(ALL:ALL) ALL
   usermod -aG wheel "$username"
   ```

1. ```sh
   pacman -S --needed --noconfirm \
     base base-devel man-db man-pages wget git \
     xorg-server xorg-apps \
     lightdm lightdm-gtk-greeter \
     awesome
   ```
   ```sh
   systemctl enable lightdm.service
   ```