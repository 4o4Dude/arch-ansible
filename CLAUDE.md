# Instructions pour les agents IA — arch-ansible

Installe le bureau Arch + Hyprland de 4o4Dude **à distance par SSH** sur une Arch de base
(2ᵉ méthode d'installation ; la 1ʳᵉ est `restaurer.sh` dans le dépôt `dotfiles`).
Lis aussi `~/dotfiles/CLAUDE.md` : préférences de l'utilisateur (français, explications simples,
demander avant de changer son usage, tester avant de dire « fini »).

- **Une seule source de vérité : le dépôt `dotfiles`** (sur la machine qui lance, `dotfiles_local`).
  Listes `paquets/*.txt`, `paquets-stow.sh`, `systeme/`, scripts : on les **lit**, on ne les recopie pas ici.
  Si `restaurer.sh` change, refléter le changement dans les rôles (et inversement).
- Rôles : preparation (raw : python, rsync ; sudo seulement s'il manque quelque chose) → base → **materiel**
  → paquets → dotfiles → systeme → services → docker → bureau.
- **Matériel détecté, jamais écrit à la main** : `dotfiles/materiel/materiel.sh` (lancé sur la cible par le
  module `script`, même script que `restaurer.sh`). Modes : (rien) détection clé=valeur · `paquets` · `tous` ·
  `hyprland` (→ `~/.config/hypr/machine.lua`, hors dépôt) · `systeme` (root : NVIDIA modeset/early KMS/veille,
  thermald, outils de VM). Le rôle `materiel` (tag always) fixe `materiel`, `paquets_materiel`, `sauvegarde_auto`.
  Testé : Qilive (intel/intel), VM (kvm), PC principal sous Zorin (amd + nvidia moderne seule).
- README **court** (but + commandes) : les détails vont ici, pas dans le README.
- Doit rester **idempotent** (relancer = aucun changement) et compatible `--check`.
- Piège de précédence : des vars écrites dans `inventaire.yml` sont **moins prioritaires** que `group_vars/all.yml`.
- VM détectée → **pas de sauvegarde quotidienne** (elle pousserait la liste de paquets de la VM dans `dotfiles`).
- Accélération 3D d'une VM : Spice OpenGL exige `listen=none` ; avec NVIDIA propriétaire + libvirt système
  (Zorin/Ubuntu) → `eglInitialize failed` (AppArmor) : laissé sans 3D (llvmpipe).
- PC principal (Lenovo LOQ 15ARP9, Ryzen 7435HS **sans iGPU**, RTX 4060, Wi-Fi MT7921) : ESP de **96 Mo**
  partagée avec Windows → GRUB (pas d'UKI) ; Secure Boot à désactiver ; Arch remplace Zorin, Windows gardé.
- Services : seulement **activés** (pas démarrés) pour ne pas couper le SSH en cours (NetworkManager).
- Docker **rootless** (rôle `docker`) : docker système désactivé, utilisateur retiré du groupe `docker`, `docker.socket` utilisateur, contexte `rootless`. Paquets lus dans les listes des dotfiles.
- AUR : sudoers temporaire `99-ansible-aur` retiré dans un `always:`.
- Dossiers personnels : `xdg-user-dirs-update --force` avec `LANG={{ langue }}` **avant stow** (une session
  SSH est en « C » → Desktop/Downloads…) ; une tâche fusionne les anciens dossiers anglais dans les français.
- Apparence non stockée dans les fichiers : gsettings `color-scheme prefer-dark`, `font-name Rubik 11`, etc.
  (rôle bureau, via `dbus-run-session`) — à garder synchronisé avec `restaurer.sh` (étape 6 bis).
- Démarrage GRUB (VM) ≠ UKI (Qilive) : l'écran de connexion ne reconstruit le logo que si
  `linux.preset` contient `default_uki=` ; sinon `/boot/EFI/Linux/arch-linux.efi` est retiré.
- Depuis le PC Qilive, la VM est joignable par rebond SSH (`~/.ssh/config` : `hote` = jordvn@192.168.111.100,
  `arch-vm` = dark@192.168.122.164 via `hote`) : `ansible-playbook site.yml -K -e ansible_host=arch-vm`.
- Jamais : plan B de veille du Qilive, réglages de démarrage, Wi-Fi, clés SSH, épinglés.
- Vérifier : `ansible-playbook site.yml --syntax-check` ; tests de logique en local (connection: local)
  sans `become`. Collections : `ansible-galaxy collection install -r requirements.yml`.
