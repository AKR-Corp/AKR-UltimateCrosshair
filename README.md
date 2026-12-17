<div align="center">

<img src="https://corp.akra13.fr/Softwares%20Images/Ultimate%20Crosshair%20Icon.png" width="120" alt="AKR Ultimate Crosshair" />

# AKR Ultimate Crosshair

**Un viseur (crosshair) entièrement personnalisable pour améliorer votre précision en jeu, sous Windows et sous Linux.**

![Windows](https://img.shields.io/github/v/release/AKR-Corp/AKR-UltimateCrosshair?label=Windows&color=0078D4)
![Linux](https://img.shields.io/github/v/release/AKR-Corp/AKR-UltimateCrosshair?filter=*-linux&label=Linux&logo=linux&logoColor=black&color=FCC624)
![Licence](https://img.shields.io/badge/licence-propriétaire-red)
[![Site officiel](https://img.shields.io/badge/site-corp.akra13.fr-6e40c9)](https://corp.akra13.fr/produits/ultimate-crosshair/)

</div>

---

## 📸 Aperçu

<div align="center">
<img src="https://corp.akra13.fr/Softwares%20Images/Ultimate%20Crosshair.png" width="700" alt="Aperçu AKR Ultimate Crosshair" />
</div>

## ✨ À propos

AKR Ultimate Crosshair est un outil de crosshair **entièrement personnalisable**. Améliorez votre visée avec un réticule qui vous ressemble et vous convient le mieux : choisissez parmi des modèles prédéfinis, importez le vôtre, ou dessinez-le directement depuis l'application.

## 🚀 Fonctionnalités

- **Personnalisation complète :** ajustement libre de la taille et de la couleur du viseur.
- **Création sur mesure :** outil de dessin intégré pour concevoir son propre modèle.
- **Importation facilitée :** possibilité d'utiliser ses propres images comme viseur.
- **Viseurs prédéfinis :** large bibliothèque de modèles de base inclus.
- **Simulation d'affichage :** mode "plein écran fenêtré" forcé pour une compatibilité maximale.
- **Moniteur de performance :** compteur FPS intégré.

Une version **Premium** débloque des fonctionnalités avancées supplémentaires.

## 📥 Téléchargement

<div align="center">
<table>
<tr>
<td width="50%" align="center" valign="top">
<h3>🖥️ Windows</h3>
<a href="https://dl.akra13.fr/AKRUltimateCrosshair">👉 <b>Télécharger le setup</b></a>
<br><br>
Windows 10 et 11
</td>
<td width="50%" align="center" valign="top">
<h3>🐧 Linux</h3>
<a href="https://dl.akra13.fr/UltimateCrosshairLinuxAppImage"><b>AppImage</b></a> ·
<a href="https://dl.akra13.fr/UltimateCrosshairLinuxDeb"><b>deb</b></a> ·
<a href="https://dl.akra13.fr/UltimateCrosshairLinuxRpm"><b>rpm</b></a>
<br><br>
x86_64, ou <a href="#-installer-sous-linux">en une commande</a>
</td>
</tr>
</table>
</div>

Retrouvez toutes les informations, captures d'écran et le détail des fonctionnalités sur la page officielle du logiciel :
**[corp.akra13.fr/produits/ultimate-crosshair/](https://corp.akra13.fr/produits/ultimate-crosshair/)**

## 🐧 Installer sous Linux

Cette commande choisit le format adapté à votre distribution et vérifie l'empreinte du fichier avant de l'installer :

```bash
curl -fsSL https://dl.akra13.fr/UltimateCrosshairLinux | bash
```

| Distribution | Format installé | Démarrage vérifié sur |
|---|---|---|
| Ubuntu, Debian et dérivées | `deb` | Ubuntu 22.04 et 24.04, Debian 13 (KDE Plasma sous Wayland) |
| Fedora et dérivées | `rpm` | Fedora 45 |
| openSUSE | `rpm` | Tumbleweed |
| Arch, SteamOS et autres | `AppImage` | Arch |

<details>
<summary><b>Installation manuelle</b></summary>

```bash
# Ubuntu, Debian
sudo apt install ./AKR-Ultimate-Crosshair.deb

# Fedora
sudo dnf install ./AKR-Ultimate-Crosshair.rpm

# AppImage
chmod +x AKR-Ultimate-Crosshair.AppImage && ./AKR-Ultimate-Crosshair.AppImage
```

</details>

<details>
<summary><b>Désinstallation</b></summary>

Depuis les **Paramètres** du logiciel, ou en ligne de commande :

```bash
sudo apt remove akr-ultimate-crosshair      # deb
sudo dnf remove akr-ultimate-crosshair      # rpm, Fedora
sudo zypper remove akr-ultimate-crosshair   # rpm, openSUSE
```

</details>

<details>
<summary><b>Bon à savoir</b></summary>

- **Wayland :** le viseur s'affiche grâce à XWayland, présent par défaut sur les principaux bureaux. Si un raccourci ne répond pas, associez `akr-ultimate-crosshair --toggle` à une touche dans les réglages de votre bureau.
- **Jeux en plein écran :** préférez le mode fenêtré sans bordure, pour que le viseur reste au premier plan.
- **Compteur FPS et plein écran fenêtré :** jeux X11 et XWayland, donc Proton et Wine compris dans leur réglage habituel.
- **Mode Jeu (Steam Deck, Bazzite) :** pris en charge depuis la 1.0.1, vérifié avec gamescope sur ordinateur, pas encore sur un vrai Steam Deck.
- **Pas encore testés :** cartes graphiques AMD, Intel et NVIDIA. La version ARM n'existe pas.

</details>

## ℹ️ À propos d'AKR Corp

AKR Ultimate Crosshair fait partie de la suite de logiciels développés par **[AKR Corp](https://corp.akra13.fr)**.
Retrouvez tous nos outils sur **[corp.akra13.fr](https://corp.akra13.fr)**.

## 📄 Licence

Logiciel propriétaire — © AKR Corp. Ce dépôt sert de vitrine publique ; le code source n'est pas distribué ici. Toute redistribution du logiciel sans autorisation est interdite.
