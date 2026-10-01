# Instructions pour les agents IA — arch-ansible

Installe le bureau Arch + Hyprland de 4o4Dude **à distance par SSH** sur une Arch de base
(2ᵉ méthode d'installation ; la 1ʳᵉ est `restaurer.sh` dans le dépôt `dotfiles`).
Lis aussi `~/dotfiles/CLAUDE.md` : préférences de l'utilisateur (français, explications simples,
demander avant de changer son usage, tester avant de dire « fini »).

- **Une seule source de vérité : le dépôt `dotfiles`** (sur la machine qui lance, `dotfiles_local`).
  Listes `paquets/*.txt`, `paquets-stow.sh`, `systeme/`, scripts : on les **lit**, on ne les recopie pas ici.
  Si `restaurer.sh` change, refléter le changement dans les rôles (et inversement).
- Rôles : preparation (raw : python, rsync) → base → paquets → dotfiles → systeme → services → bureau.
- Doit rester **idempotent** (relancer = aucun changement) et compatible `--check`.
- Précédence : réglages du groupe `vm` dans `group_vars/vm.yml` (les vars écrites dans `inventaire.yml`
  sont **moins prioritaires** que `group_vars/all.yml` → piège déjà rencontré).
- VM : pas de paquets matériels du PC Qilive, + qemu-guest-agent/spice-vdagent/mesa,
  **pas de sauvegarde quotidienne** (elle pousserait la liste de paquets de la VM dans `dotfiles`).
- Services : seulement **activés** (pas démarrés) pour ne pas couper le SSH en cours (NetworkManager).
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
