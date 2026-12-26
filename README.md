# RepoShield — Releases

**Binaires officiels de RepoShield**, l’application de sécurité pour vos dépôts GitHub : scanners de secrets, dépendances, IaC, workflows GitHub Actions, suivi des problèmes, activité IA.

Ce dépôt est **public par design** : il ne contient que les workflows de build et les binaires compilés. Le code source vit dans un dépôt privé et n’est jamais publié ici.

## Installer

Rendez-vous sur la page [Releases](https://github.com/EnsiFlow/RepoShield-releases/releases) et téléchargez le fichier correspondant à votre plateforme :

| Plateforme | Fichier |
|---|---|
| Linux (Debian/Ubuntu) | `RepoShield_0.1.0_amd64.deb` |
| Linux (Fedora/RHEL) | `RepoShield-0.1.0-1.x86_64.rpm` |
| Linux (portable) | `RepoShield_0.1.0_amd64.AppImage` |
| Android (arm64) | `RepoShield-0.1.0-android-aarch64.apk` |

### Linux

```sh
sudo apt install ./RepoShield_0.1.0_amd64.deb        # Debian/Ubuntu
sudo dnf install ./RepoShield-0.1.0-1.x86_64.rpm     # Fedora
./RepoShield_0.1.0_amd64.AppImage                    # portable
```

### Android

Installez l’APK directement depuis l’appareil (autorisez les installations depuis cette source si nécessaire). L’APK est signé et cible par défaut l’API sur le réseau local : `http://192.168.1.170:8080` — l’API doit donc tourner sur cette adresse sur votre réseau.

### Premier lancement

1. Lancez RepoShield et choisissez **Se connecter avec GitHub**.
2. Autorisez l’application dans le navigateur, puis revenez dans RepoShield.
3. Connectez vos installations GitHub et lancez vos premiers scans.

Les jetons restent dans le trousseau du système (ou Android Keystore) — jamais exposés au code JavaScript, jamais écrits en clair sur le disque.

## Comment les releases sont produites

Les builds sont déclenchés manuellement depuis l’onglet **Actions** de ce dépôt :

- **`Android APK`** — build Android seul (rapide, pas de build Linux). Sert à itérer sur l’APK.
- **`Release`** — build complet (Linux + Android) puis publication d’une release GitHub ici, avec les notes de version.

Chaque workflow récupère le code source depuis le dépôt privé `EnsiFlow/RepoShield` à l’aide d’un token fine-grained **en lecture seule** (`PRIVATE_REPO_TOKEN`, secret Actions). Les minutes de CI sont donc comptées sur ce dépôt public, sans exposer le source.

Les APK de release sont signés en post-build avec `apksigner` (v2 + v3) et vérifiés avant publication.

## Statut

Version actuelle : **v0.1.0** (brouillon, en validation). Les builds Windows et macOS sont prévus ultérieurement.

## Sécurité

- Les secrets ne sont pas présents dans ce dépôt (seul le nom du secret est référencé dans les workflows).
- Les binaires publiés sont des artefacts compilés uniquement — aucune source, aucune clé, aucun jeton.
- Signaler une faille : utilisez l’onglet **Security → Report a vulnerability** de ce dépôt.
