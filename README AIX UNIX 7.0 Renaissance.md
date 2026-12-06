<div align="center">

# AIX UNIX 7.0 — « Renaissance »

### Plus qu'un terminal : votre mini-cloud local.

Terminal natif, navigateur intégré, console développeur et plus de 150 outils réunis dans une seule application de bureau Linux.

[![OS](https://img.shields.io/badge/OS-Linux%20(Ubuntu%2FDebian)-E95420?style=flat-square&logo=ubuntu)](https://ubuntu.com)
[![Runtime](https://img.shields.io/badge/Runtime-Node.js%2022.x-339933?style=flat-square&logo=node.js)](https://nodejs.org)
[![Engine](https://img.shields.io/badge/Engine-Electron%20%2B%20node--pty-47848F?style=flat-square&logo=electron)](https://www.electronjs.org)
[![Terminal](https://img.shields.io/badge/Terminal-xterm.js-000000?style=flat-square)](https://xtermjs.org)
[![Version](https://img.shields.io/badge/Version-7.0.0--desktop-27c93f?style=flat-square)](#)
[![Outils](https://img.shields.io/badge/Outils-150%2B-27c93f?style=flat-square)](#)

<!-- Ajoutez votre capture d'écran dans docs/screenshot.png -->
![AIX UNIX 7.0 en action](docs/screenshot.png)

</div>

---

## Pourquoi AIX UNIX ?

Les terminaux classiques font une seule chose : afficher un shell.  
**AIX UNIX fait tourner tout votre environnement de développement au même endroit.**

Imaginez la console de Google Cloud — mais **en local, sur votre machine, sans compte, sans facture, sans latence réseau.**

| Vous voulez… | Avec un terminal classique | Avec AIX UNIX |
| :--- | :--- | :--- |
| Lancer un serveur sur un port | Terminal + navigateur externe | **Tout dans la même fenêtre** |
| Voir le résultat web | Ouvrir Chrome / Firefox | **Navigateur intégré, aucun navigateur externe requis** |
| Déboguer (réseau, console, perf.) | Outils séparés | **Console développeur intégrée** |
| Suivre plusieurs exécutions | Jongler entre fenêtres | **Plusieurs pages / vues en parallèle** |
| Demander de l'aide | Chercher sur le web | **Commande `ask` (IA) dans le shell** |

---

## Fonctionnalités clés

### Un vrai shell, pas une simulation
- Connexion directe à votre `/bin/bash` via un pseudo-terminal (`node-pty`).
- Toutes vos commandes réelles fonctionnent : `apt`, `gcc`, `git`, `vim`, `htop`, Docker…
- Rendu `xterm.js` : couleurs 24-bit, séquences ANSI complètes, UTF-8.

### Un navigateur intégré, multi-ports
- Lancez vos services sur **n'importe quel port** (`3000`, `8080`, `5173`…) et affichez-les **directement dans l'application**.
- Moteur de rendu embarqué : pas besoin de Chrome, Firefox ou autre navigateur installé.
- Visualisez **plusieurs pages en parallèle** pour suivre vos exécutions en temps réel.

### Une console développeur complète
- Éléments, Console, Sources, Réseau, Performance, Sécurité.
- Inspecteur mémoire, conditions réseau, blocage de requêtes, moniteur de performance, simulation de capteurs, et plus.

### Plus de 150 outils intégrés
- Une boîte à outils complète accessible depuis une seule interface.
- Pensée comme un **mini-cloud local** : vos services, vos logs, votre console — chez vous.

### Assistant IA (`ask`)
```bash
ask "trouver tous les fichiers de plus de 100 Mo modifiés depuis 7 jours"
```

### Design soigné
- Thème sombre immersif (`#0a0e14`, accents vert `#27c93f`), barre de titre épurée, typographie monospace moderne.

---

## Web vs Desktop : l'évolution

| Critère | Ancienne version Web (Next.js) | AIX UNIX 7.0 Desktop |
| :--- | :--- | :--- |
| Architecture | Application dans un navigateur | **Application native Electron** |
| Shell | Simulé en JavaScript | **Vrai `/bin/bash` via PTY** |
| Commandes | ~60 commandes émulées | **100 % de vos binaires Linux** |
| Paquets | 816 paquets fictifs (JSON) | **Votre vrai `apt` / `dpkg`** |
| Navigateur | Dépend d'un navigateur externe | **Navigateur intégré multi-ports** |
| Outils | Limités | **150+ outils + console développeur** |
| IA | Route API distante | **Commande `ask` directe** |
| Lancement | `npm run dev` + navigateur | **`./run.sh start` ou paquet `.deb`** |

---

## Prérequis

Testé sur **Ubuntu 22.04 / 24.04 LTS** et dérivés Debian (x86_64).

```bash
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt update && sudo apt install -y nodejs build-essential python3
```

---

## Installation rapide

```bash
# 1. Décompresser
unzip aix-terminal-desktop.zip -d ~/aix-terminal-desktop
cd ~/aix-terminal-desktop
chmod +x run.sh

# 2. Installer (compilation native de node-pty : 3 à 5 min)
./run.sh install

# 3. Lancer
./run.sh start
```

La fenêtre s'ouvre avec votre bash réel. Tout fonctionne immédiatement.

---

## Configuration de l'IA

Créez `.z-ai-config` dans le dossier du projet ou dans votre `$HOME` :

```json
{
  "baseUrl": "https://api.z.ai/api/v1",
  "apiKey": "votre_cle_z_ai"
}
```

> [!NOTE]
> Clé disponible sur [z.ai](https://z.ai). Sans clé, le terminal fonctionne normalement ; seule la commande `ask` vous demandera de la configurer.

> [!WARNING]
> Ne publiez jamais votre fichier `.z-ai-config` sur GitHub. Ajoutez-le à votre `.gitignore`.

---

## Paquet Debian (.deb)

```bash
./run.sh build
sudo dpkg -i dist/AIX-UNIX-Terminal_7.0.0_amd64.deb
```

L'icône **AIX UNIX Terminal** apparaît ensuite dans le menu d'applications Ubuntu / GNOME.

---

## Commandes `run.sh`

| Commande | Action |
| :--- | :--- |
| `./run.sh install` | Installe les dépendances et compile `node-pty` |
| `./run.sh start` | Lance AIX UNIX |
| `./run.sh dev` | Lance avec la console développeur ouverte |
| `./run.sh build` | Génère le paquet `.deb` dans `dist/` |

---

## Dépannage

<details>
<summary><b>Erreur <code>EADDRINUSE: address already in use 127.0.0.1:3000</code></b></summary>

Un autre processus utilise déjà le port. Libérez-le ou changez de port :

```bash
# Voir qui utilise le port 3000
sudo lsof -i :3000

# Arrêter le processus
kill <PID>

# Ou lancer sur un autre port
--port 3001
```
</details>

<details>
<summary><b>Échec de compilation de <code>node-pty</code></b></summary>

```bash
sudo apt install -y build-essential python3
./run.sh install
```
</details>

---

## Structure du projet

```text
aix-terminal-desktop/
├── main.js          # Processus principal Electron + pont PTY + client IA
├── preload.js       # Pont IPC sécurisé Electron ↔ interface
├── run.sh           # Script maître (install, start, dev, build)
├── package.json     # Dépendances et scripts de build
├── build/
│   └── icon.png     # Icône 512×512
└── renderer/
    ├── index.html   # Interface et barre de titre
    ├── renderer.js  # xterm.js + commande ask
    └── style.css    # Thème sombre AIX
```

---

## Feuille de route

- [x] Vrai shell via PTY
- [x] Navigateur intégré multi-ports
- [x] Console développeur intégrée
- [x] Assistant IA `ask`
- [x] Paquet `.deb`
- [ ] Onglets et panneaux divisés
- [ ] Paquets AppImage / RPM
- [ ] Gestionnaire visuel des ports et services

---

## Auteur

**Aissa Mohammedi** — Créateur d'AIX UNIX 7.0 « Renaissance »

Tous droits réservés.

<div align="center">

**Si AIX UNIX vous plaît, laissez une étoile sur le dépôt.**

</div>
