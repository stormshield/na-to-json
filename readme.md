# NABACKUPTOJSON

**[Français](#francais)** | **[English](#english)**

---

<a id="francais"></a>

## 🇫🇷 Français

### Présentation

naBackupToJson est une application Windows et Linux (Ubuntu) destinée à l'exploitation des sauvegardes de configuration des firewalls Stormshield Network Security (SNS).

L'application permet de :

- **Convertir** une sauvegarde de configuration (fichier `.na`) en un fichier JSON unique et structuré, prêt pour l'audit : les règles de filtrage et de NAT y figurent dans l'ordre d'évaluation du firewall, avec leurs séparateurs et leurs commentaires, et les listes d'enregistrements (comptes administrateurs, règles MIME, propositions de chiffrement VPN) y sont reprises ligne par ligne,
- **Explorer** le contenu d'une sauvegarde avant de l'exporter : arborescence, recherche, filtres par type et lecture des fichiers de configuration, avec recherche dans le fichier affiché et copie des lignes sélectionnées,
- **Comparer** deux sauvegardes et identifier les éléments ajoutés, supprimés et modifiés,
- **Identifier** le firewall de chaque sauvegarde : modèle et firmware affichés dès sa sélection, et, en option, écrits dans le JSON avec le numéro de série et la date de la sauvegarde,
- **Automatiser** la conversion et la comparaison en ligne de commande.

![Comparaison de deux sauvegardes](Docs/images/fr/06-comparaison-unifiee.png)

> [!IMPORTANT]
> Les sauvegardes sont traitées exclusivement sur le poste de travail. Aucune donnée n'est transmise sur le réseau et les mots de passe ne sont jamais enregistrés.

### Configuration requise

| Élément | Description |
| :--- | :--- |
| Système d'exploitation | Windows 10 ou Windows 11, 64 bits, ou Ubuntu 24.04 ou version ultérieure, 64 bits (x64). |
| .NET (Windows) | [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) pour l'application graphique. L'outil en ligne de commande fonctionne sans installation de .NET. Sous Linux, rien n'est à installer. |
| decbackup | Outil de décodage des sauvegardes `.na` : `decbackup.exe` sous Windows, `decbackup` sous Linux. Il n'est pas fourni avec l'application. |

### Installation

naBackupToJson est disponible sous deux formes, dans la page **Releases** du dépôt :

| Fichier | Description |
| :--- | :--- |
| `naBackupToJson-<version>-setup-win-x64.exe` | Installateur. L'installation pour l'utilisateur courant ne nécessite pas de droits d'administration. |
| `naBackupToJson-<version>-portable-win-x64.zip` | Version portable. Les réglages sont enregistrés dans le dossier de l'application, par exemple sur une clé USB. |
| `naBackupToJson-<version>-linux-amd64.deb` | Paquet Ubuntu : entrée dans le menu des applications, ouverture des fichiers `.na` par double-clic et commandes `naBackupToJson` et `naBackupToJson-cli`. |
| `naBackupToJson-<version>-portable-linux-x64.tar.gz` | Version portable Linux. Les réglages sont enregistrés dans le dossier de l'application. |

Pour installer et utiliser naBackupToJson :

1. Lancez l'installateur, ou décompressez la version portable dans un dossier accessible en écriture,
2. Copiez votre `decbackup.exe` dans le dossier de l'application, ou indiquez son emplacement dans **Paramètres** > **Chemin de decbackup.exe**,
   > `decbackup.exe` est disponible sur [MyStormshield](https://mystormshield.eu/download/detailed?product=2&model=17) dans la section `Tools` => `Windows Binaries` ou `Linux Binaries`. 
3. Lancez naBackupToJson,
4. Déposez une sauvegarde `.na` sur la fenêtre, puis cliquez sur **Convertir**.

> [!NOTE]
> Si naBackupToJson est déjà installé, l'installateur propose de mettre à jour, de désinstaller ou d'annuler.

Sous Ubuntu :

```bash
sudo apt install ./naBackupToJson-<version>-linux-amd64.deb
chmod +x ~/outils/decbackup    # puis indiquez son emplacement dans Paramètres > Chemin de decbackup
```

Pour l'archive portable et le dépannage, consultez la page **Installation** du Wiki.

### Demandes d'amélioration et signalement de bugs

Toute demande d'amélioration ou tout signalement de bug passe par l'onglet **Issues** du dépôt GitHub :

1. Ouvrez l'onglet **Issues**, puis cliquez sur **New issue**,
2. Décrivez la demande ou le problème : version de l'application, système d'exploitation, étapes pour le reproduire et message affiché,
3. Cliquez sur **Create**.

> [!WARNING]
> Ne joignez jamais de sauvegarde (`.na`), d'export JSON ni de mot de passe à une issue : les issues sont publiques. Utilisez plutôt des extraits anonymisés.

---

<a id="english"></a>

## 🇬🇧 English

### Overview

naBackupToJson is a Windows and Linux (Ubuntu) application for working with configuration backups of Stormshield Network Security (SNS) firewalls.

The application allows you to:

- **Convert** a configuration backup (`.na` file) into a single, structured JSON file, ready for audit: filter and NAT rules appear in the firewall evaluation order, with their separators and comments, and lists of records (administrator accounts, MIME rules, VPN encryption proposals) are kept line by line,
- **Explore** the content of a backup before exporting it: tree, search, filters by type and reading of configuration files, with search in the file shown and copy of the selected lines,
- **Compare** two backups and identify the items added, removed and modified,
- **Identify** the firewall of each backup: model and firmware shown as soon as it is selected, and optionally written to the JSON with the serial number and backup date,
- **Automate** conversion and comparison from the command line.

![Comparison of two backups](Docs/images/en/06-comparaison-unifiee.png)

> [!IMPORTANT]
> Backups are processed only on the workstation. No data is sent over the network and passwords are never saved.

### System requirements

| Item | Description |
| :--- | :--- |
| Operating system | Windows 10 or Windows 11, 64-bit, or Ubuntu 24.04 or later, 64-bit (x64). |
| .NET (Windows) | [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/10.0) for the graphical application. The command-line tool runs without any .NET installation. On Linux, nothing needs to be installed. |
| decbackup | Tool that decodes `.na` backups: `decbackup.exe` on Windows, `decbackup` on Linux. It is not included with the application. |

### Installation

naBackupToJson is available in two forms, on the repository **Releases** page:

| File | Description |
| :--- | :--- |
| `naBackupToJson-<version>-setup-win-x64.exe` | Installer. Installing for the current user does not require administrator rights. |
| `naBackupToJson-<version>-portable-win-x64.zip` | Portable version. Settings are saved in the application folder, for example on a USB drive. |
| `naBackupToJson-<version>-linux-amd64.deb` | Ubuntu package: applications menu entry, `.na` files opened by double-click, and the `naBackupToJson` and `naBackupToJson-cli` commands. |
| `naBackupToJson-<version>-portable-linux-x64.tar.gz` | Linux portable version. Settings are saved in the application folder. |

To install and use naBackupToJson:

1. Run the installer, or extract the portable version into a writable folder,
2. Copy your `decbackup.exe` into the application folder, or set its location in **Settings** > **Path to decbackup.exe**,
   > `decbackup.exe` is available on [MyStormshield](https://mystormshield.eu/download/detailed?product=2&model=17) in the `Tools` => `Windows Binaries` or `Linux Binaries` section.
3. Start naBackupToJson,
4. Drop a `.na` backup on the window, then click **Convert**.

> [!NOTE]
> If naBackupToJson is already installed, the installer offers to update, uninstall or cancel.

On Ubuntu:

```bash
sudo apt install ./naBackupToJson-<version>-linux-amd64.deb
chmod +x ~/tools/decbackup    # then set its location in Settings > Path to decbackup
```

For the portable archive and troubleshooting, see the Wiki page **Installation**.

### Feature requests and bug reports

Submit every feature request or bug report through the repository **Issues** tab on GitHub:

1. Open the **Issues** tab, then click **New issue**,
2. Describe the request or the problem: application version, operating system, steps to reproduce and message displayed,
3. Click **Create**.

> [!WARNING]
> Never attach a backup (`.na`), a JSON export or a password to an issue: issues are public. Use anonymized excerpts instead.