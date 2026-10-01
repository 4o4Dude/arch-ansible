# arch-ansible

Installe mon bureau Arch + Hyprland sur n'importe quel PC, à distance par SSH.
Le matériel (Intel, AMD, NVIDIA, VM, portable) est détecté automatiquement.

## Prérequis

- Sur la cible : une Arch de base (`archinstall`, profil **Minimal**, NetworkManager, utilisateur `dark`, `openssh`)
  puis `sudo systemctl enable --now sshd`.
- Sur la machine qui lance :

```bash
sudo pacman -S --needed ansible-core rsync git github-cli
gh repo clone 4o4Dude/dotfiles ~/dotfiles
gh repo clone 4o4Dude/arch-ansible ~/arch-ansible
cd ~/arch-ansible
ansible-galaxy collection install -r requirements.yml
ssh-copy-id dark@ADRESSE
```

Mettre l'adresse de la cible dans `inventaire.yml`.

## Lancer

```bash
ansible-playbook site.yml -K
```

Puis redémarrer la cible.

| Option | Effet |
|---|---|
| `--tags paquets` | une seule étape (`base`, `paquets`, `dotfiles`, `systeme`, `services`, `bureau`) |
| `--check --diff` | montre ce qui changerait, sans rien faire |
