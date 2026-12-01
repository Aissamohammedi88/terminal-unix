# AIX UNIX Terminal 7.0 — "Renaissance"

> **Terminal de bureau natif sous Linux** propulsé par Electron, `node-pty` et `xterm.js`.  
> Connecté directement à votre shell système réel (`/bin/bash`), avec moteur d'assistance IA intégré et packaging autonome Debian.

[![OS](https://img.shields.io/badge/OS-Linux%20(Ubuntu%2FDebian)-E95420?style=flat-square&logo=ubuntu)](https://ubuntu.com)
[![Runtime](https://img.shields.io/badge/Runtime-Node.js%2022.x-339933?style=flat-square&logo=node.js)](https://nodejs.org)
[![Framework](https://img.shields.io/badge/Engine-Electron%20%2B%20node--pty-47848F?style=flat-square&logo=electron)](https://www.electronjs.org)
[![Terminal](https://img.shields.io/badge/Terminal-xterm.js-000000?style=flat-square)](https://xtermjs.org)
[![Version](https://img.shields.io/badge/Version-7.0.0--desktop-blue?style=flat-square)](https://github.com)

---

## 🚀 Présentation

**AIX UNIX Terminal 7.0 "Renaissance"** est une application desktop haute performance conçue pour offrir une véritable expérience de terminal natif.

Contrairement aux émulateurs web bridés ou aux bacs à sable en navigateur, AIX UNIX s'interface directement avec le noyau Linux via un pseudo-terminal (PTY). Vos commandes système réelles (`apt`, `gcc`, `git`, `vim`, `htop`, Docker, etc.) s'exécutent avec leurs permissions complètes, leurs flux standards (`stdin`/`stdout`/`stderr`) et leur rapidité native.

### Points forts
- **Véritable PTY système** : Exécution directe dans votre shell local via `node-pty`.
- **Rendu xterm.js accéléré** : Fluidité maximale, support complet des séquences ANSI, des couleurs 24-bit et de l'encodage UTF-8.
- **Assistant IA contextuel (`ask`)** : Interrogez l'intelligence artificielle directement dans votre session pour générer ou expliquer des commandes complexes.
- **Design soigné macOS-like** : Palette sombre immersive (`#0a0e14`, accents vert `#27c93f`), barre de titre épurée et typographie monospace moderne.
- **Packaging prêt pour la distribution** : Création de paquets `.deb` intégrés nativement au menu d'applications Ubuntu / Debian.

---

## 📊 Évolution : Version Web vs Version Desktop Native

| Critère | Ancienne version Web (Next.js) | AIX UNIX Terminal 7.0 Desktop |
| :--- | :--- | :--- |
| **Architecture** | Application web / Navigateur | **Application native Electron** |
| **Shell** | Émulé / Simulé en JavaScript | **Véritable `/bin/bash` via PTY** |
| **Commandes** | Catalogue limité (~60 commandes) | **100 % de vos binaires et scripts Linux** |
| **Gestion des paquets** | 816 packages fictifs en JSON | **Votre gestionnaire système réel (`apt`, `dpkg`)** |
| **Performance** | Dépendante du thread JS navigateur | **Flux PTY natif C++ compilé sans latence** |
| **Intégration IA** | Route API serveur distante | **SDK direct & interception locale optimisée** |
| **Lancement** | `npm run dev` (requiert un navigateur) | **Application autonome (`./run.sh start` ou `.deb`)** |

---

## 🛠️ Prérequis système

Testé et validé sur **Ubuntu 22.04 LTS / 24.04 LTS** et dérivés Debian (x86_64).

```bash
# 1. Mise à jour et dépendances de compilation C++ (nécessaires pour compiler node-pty)
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt update && sudo apt install -y nodejs build-essential python3
```

---

## ⚡ Installation & Démarrage rapide

### 1. Décompression de l'archive
```bash
cd ~/Téléchargements
unzip aix-terminal-desktop.zip -d ~/aix-terminal-desktop
cd ~/aix-terminal-desktop
chmod +x run.sh
```

### 2. Compilation des modules natifs & lancement
```bash
# Installation des paquets et compilation C++ de node-pty (3 à 5 minutes selon le CPU)
./run.sh install

# Lancement immédiat de la fenêtre AIX UNIX
./run.sh start
```

La fenêtre AIX UNIX s'ouvre avec votre bash réel connecté via PTY. Toutes vos commandes Linux natives fonctionnent immédiatement.

---

## 🤖 Configuration de l'Assistant IA (`ask`)

AIX UNIX intègre la commande native `ask` qui permet d'interagir avec l'IA directement depuis la ligne de commande du terminal.

1. Créez un fichier `.z-ai-config` dans le dossier `aix-terminal-desktop` (ou à la racine de votre `$HOME`) :
```json
{
  "baseUrl": "https://api.z.ai/api/v1",
  "apiKey": "votre_cle_z_ai"
}
```

> **Note :** Obtenez votre clé sur [https://z.ai](https://z.ai). Sans cette clé, le terminal fonctionne parfaitement pour toutes vos commandes Linux, mais la commande `ask` retournera une invite demandant la clé.

2. **Exemple d'utilisation dans le terminal :**
```bash
ask "comment chercher tous les fichiers de plus de 100 Mo modifiés depuis 7 jours ?"
```

---

## 📦 Création du paquet Debian (.deb)

Pour installer AIX UNIX de façon permanente dans votre système et l'avoir disponible dans le lanceur d'applications :

```bash
# Génération du paquet binaire
./run.sh build

# Installation du paquet Debian
sudo dpkg -i dist/AIX-UNIX-Terminal_7.0.0_amd64.deb
```

Après installation, l'icône **AIX UNIX Terminal** apparaît directement dans votre menu d'applications Ubuntu/GNOME.

---

## 📂 Structure du projet

```text
aix-terminal-desktop/
├── main.js               # Processus principal Electron + bridge PTY (bash réel) + client Z.ai
├── preload.js            # Context bridge IPC sécurisé entre Electron et le DOM
├── run.sh                # Script maître d'orchestration (install, start, dev, build)
├── package.json          # Dépendances Electron, xterm, node-pty & scripts de build
├── build/
│   └── icon.png          # Icône vectorielle haute résolution (512×512)
└── renderer/
    ├── index.html        # UI avec barre de titre macOS-like
    ├── renderer.js       # Instance xterm.js + interception commande ask
    └── style.css         # Thème sombre AIX (#0a0e14, accents vert #27c93f)
```

---

## 📋 Commandes du script d'administration (`run.sh`)

| Commande | Action |
| :--- | :--- |
| `./run.sh install` | `npm install` et recompilation native de `node-pty` pour votre noyau Linux. |
| `./run.sh start` | Lance la fenêtre AIX UNIX en mode standard. |
| `./run.sh dev` | Lance l'application avec les outils de développement (DevTools) ouverts. |
| `./run.sh build` | Compile et assemble le paquet installable `.deb` sous `dist/`. |

---

## 👤 Auteur & Licence

- **Créateur & Licencié** : Aissa Mohammedi — AIX UNIX 7.0 *"Renaissance"*
- **Droits réservés** : Architecture desktop haute performance Linux.
