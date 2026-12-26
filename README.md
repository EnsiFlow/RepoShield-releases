# RepoShield

RepoShield est une application de sécurité pour vos dépôts GitHub. Elle détecte les secrets exposés, les vulnérabilités de dépendances, les failles de configuration IaC et les problèmes dans vos workflows GitHub Actions, puis vous aide à les corriger — avec un suivi des problèmes et une assistance IA intégrée.

Ce dépôt publie les binaires officiels de l’application, pour Linux et Android. Le code source se trouve dans un dépôt privé ; seuls les programmes compilés sont distribués ici.

## Télécharger

Choisissez la version correspondant à votre système sur la page [Releases](https://github.com/EnsiFlow/RepoShield-releases/releases) :

| Plateforme | Fichier à télécharger |
|---|---|
| Linux — Debian / Ubuntu | `RepoShield_0.1.0_amd64.deb` |
| Linux — Fedora / RHEL | `RepoShield-0.1.0-1.x86_64.rpm` |
| Linux — portable | `RepoShield_0.1.0_amd64.AppImage` |
| Android (arm64) | `RepoShield-0.1.0-android-aarch64.apk` |

### Linux

```sh
# Debian / Ubuntu
sudo apt install ./RepoShield_0.1.0_amd64.deb

# Fedora / RHEL
sudo dnf install ./RepoShield-0.1.0-1.x86_64.rpm

# Portable
chmod +x RepoShield_0.1.0_amd64.AppImage
./RepoShield_0.1.0_amd64.AppImage
```

### Android

Installez l’APK directement sur votre appareil. L’application est signée et préconfigurée pour se connecter à l’API RepoShield sur le réseau local (`http://192.168.1.170:8080`) ; l’API doit être accessible depuis l’appareil au moment de la première connexion.

### Premier lancement

1. Ouvrez RepoShield et sélectionnez **Se connecter avec GitHub**.
2. Autorisez l’application dans votre navigateur.
3. Connectez vos installations GitHub, puis lancez vos scans.

Vos jetons d’accès sont conservés dans le trousseau système (ou Android Keystore) et ne sont jamais exposés au code JavaScript de l’interface.

## À propos des publications

Les binaires sont construits automatiquement par GitHub Actions à partir du code source privé, puis publiés dans ce dépôt. Les builds Android seuls permettent des itérations rapides ; les releases complètes incluent les paquets Linux et l’APK signé.

La version actuelle est la **v0.1.0**, en cours de validation. Les versions pour Windows et macOS arriveront ultérieurement.

## Signaler un problème

- Bug ou demande de fonctionnalité : ouvrez une [issue](https://github.com/EnsiFlow/RepoShield-releases/issues).
- Vulnérabilité de sécurité : utilisez l’onglet **Security → Report a vulnerability** de ce dépôt plutôt qu’une issue publique.
