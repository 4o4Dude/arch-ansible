# arch-ansible

Installe **tout mon bureau Arch + Hyprland** sur une Arch de base, à distance, par SSH.

C'est la 2ᵉ façon d'installer mon système :

| Méthode | Comment |
|---|---|
| Script | Sur la machine : cloner [`dotfiles`](https://github.com/4o4Dude/dotfiles) puis `bash ~/dotfiles/restaurer.sh` |
| **Ansible** (ce projet) | Depuis une autre machine : `ansible-playbook site.yml -K` |

Ansible lit **tout dans le dépôt `dotfiles`** (listes de paquets, services, fichiers système) :
une seule source de vérité, un changement dans `dotfiles` sert aux deux méthodes.

---

## 1. Créer la VM (machine principale, KVM/QEMU)

Télécharger l'ISO d'Arch : <https://archlinux.org/download/>, puis :

```bash
virt-install --name arch-vm --memory 4096 --vcpus 4 \
  --cdrom ~/Téléchargements/archlinux-x86_64.iso --os-variant archlinux --boot uefi \
  --disk size=40,format=qcow2,bus=virtio \
  --network network=default,model=virtio \
  --video model.type=virtio,model.acceleration.accel3d=yes \
  --graphics spice,gl.enable=yes,listen=none --channel spicevmc
```

> **Accélération 3D (facultative)** : sans elle, Hyprland marche quand même, rendu par le processeur
> (`llvmpipe`) : lent, mais suffisant pour tester l'installation.
> Pour l'activer dans virt-manager : *Affichage Spice → OpenGL* coché **et** *Écoute : Aucune*
> (sinon « SPICE GL support is local-only »), *Vidéo Virtio → Accélération 3D* cochée.
> ⚠️ Avec une carte **NVIDIA** (pilote propriétaire) et libvirt « système » (Ubuntu/Zorin), le démarrage échoue
> souvent sur `eglInitialize failed` (AppArmor + droits de `libvirt-qemu` sur `/dev/nvidia*`) : décocher
> OpenGL et l'accélération 3D. Essayé et abandonné sur le PC principal (RTX 4060, Zorin 17).

## 2. Installer une Arch de base dans la VM

Dans la VM (ISO lancée) : `archinstall`, avec :

| Option | Choix |
|---|---|
| Profil | **Minimal** |
| Réseau | **NetworkManager** |
| Utilisateur | **dark**, administrateur (sudo) |
| Paquets en plus | **openssh** |

Après le redémarrage, dans la VM :

```bash
sudo systemctl enable --now sshd
ip -br a          # note l'adresse (ex. 192.168.122.50)
```

## 3. Préparer la machine principale (une seule fois)

```bash
sudo pacman -S --needed ansible-core rsync git github-cli
gh auth login
gh repo clone 4o4Dude/dotfiles ~/dotfiles          # Ansible l'envoie dans la VM
gh repo clone 4o4Dude/arch-ansible ~/arch-ansible
cd ~/arch-ansible
ansible-galaxy collection install -r requirements.yml
ssh-copy-id dark@192.168.122.50                    # plus besoin du mot de passe SSH ensuite
```

Mettre l'adresse de la VM dans `inventaire.yml` (`ansible_host`), puis vérifier :

```bash
ansible all -m ping          # doit répondre « pong »
```

## 4. Lancer l'installation

```bash
ansible-playbook site.yml -K          # -K demande le mot de passe sudo de la VM
sudo reboot                           # dans la VM, à la fin
```

Durée : de 20 à 60 min selon la connexion (≈ 140 paquets + AUR).
**Relancer ne casse rien** : seules les étapes manquantes sont refaites.

### Par morceaux

| Commande | Ce qu'elle fait |
|---|---|
| `--tags base` | pacman.conf, miroirs, mise à jour, outils de compilation, yay |
| `--tags paquets` | paquets officiels + AUR (listes de `dotfiles/paquets/`) |
| `--tags dotfiles` | envoie `~/dotfiles`, Oh My Zsh, zsh, liens stow |
| `--tags systeme` | fichiers `/etc` de `dotfiles/systeme/etc`, sudo avec `*` |
| `--tags services` | services de `dotfiles/paquets/services-systeme.txt` |
| `--tags bureau` | couleurs matugen, dossiers, écran de connexion, réglages des applis |
| `--skip-tags maj` | sans la mise à jour complète du système |
| `--check --diff` | montre ce qui changerait, sans rien toucher |

---

## Ce qui est différent dans une VM

Réglé dans `group_vars/all.yml` (groupe `vm` de `inventaire.yml`) :

- **Pas de paquets propres au PC Qilive** : pilotes Intel, microcode, son SOF, thermald.
- **Ajout** de `qemu-guest-agent`, `spice-vdagent` (presse-papier partagé), `mesa`.
- **Pas de sauvegarde quotidienne sur GitHub** : sinon la VM enregistrerait *sa* liste de paquets dans `dotfiles`.

## Jamais installé par ce projet

- Le « plan B » de veille du PC Qilive et ses réglages de démarrage (propres à ce PC).
- Mots de passe Wi-Fi, clés SSH, épinglés du presse-papier.
