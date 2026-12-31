# Record Tool

*[English below](#english)*

Record Tool est l'application de collecte de données d'**AAM (Adaptive Attention Manager)**, un projet de recherche d'étudiants en génie logiciel à l'INSAT. Elle enregistre des signaux d'interaction (clavier, souris, changements d'application) pendant que vous travaillez, pour étudier l'attention et la charge mentale.

**Site du projet et guide d'installation :** https://ppp-attention-adaptive-manager.github.io/

Ce dépôt contient seulement les fichiers à installer, pas le code source.

## Télécharger

Les fichiers sont dans la [dernière version](../../releases/latest).

| Système | Fichier |
|---|---|
| Windows 10 / 11 (64 bits) | `record-tool-windows-x64-setup.exe` |
| Ubuntu 22.04 ou plus récent, Debian, Mint, Pop!_OS | `record-tool-linux-amd64.deb` |
| Autre Linux (64 bits) | `record-tool-linux-x86_64.AppImage` |
| Extension Chrome / Edge | `record-tool-extension.zip` |

## Consentement et vie privée, en bref

- La participation est volontaire. L'application présente le consentement complet au premier lancement, et rien n'est enregistré avant votre accord.
- **Jamais enregistrés :** le texte que vous tapez, les titres de fenêtres, les adresses et le contenu des pages, les captures d'écran, la webcam et le micro.
- **Enregistrés :** le type et le rythme des touches, les mouvements et clics de souris, les changements d'application, de fenêtre et d'onglet, le type de site et vos réponses aux courtes questions.
- Vos données sont liées à un code participant, sans nom ni e-mail : elles sont pseudonymisées, pas anonymes.
- Vos sessions restent sur votre ordinateur. Rien n'est envoyé automatiquement : vous choisissez les sessions à envoyer, dans un fichier chiffré que seule l'équipe peut ouvrir.
- Vous pouvez mettre en pause, arrêter ou supprimer une session à tout moment.

Ce résumé ne remplace pas le consentement affiché dans l'application.

## Vérifier un téléchargement

Téléchargez aussi `SHA256SUMS`, dans le même dossier.

**Windows** (PowerShell) : comparez le résultat avec la ligne du même fichier dans `SHA256SUMS`.

```powershell
Get-FileHash .\record-tool-windows-x64-setup.exe -Algorithm SHA256
```

**Linux :** la commande doit afficher `OK` (ou `Réussi`) pour chaque fichier téléchargé.

```bash
sha256sum -c SHA256SUMS --ignore-missing
```

Si les sommes diffèrent, n'installez pas le fichier et contactez l'équipe (adresse sur le site).

---

<a id="english"></a>

# Record Tool (English)

Record Tool is the data collection application of **AAM (Adaptive Attention Manager)**, a research project by software engineering students at INSAT. It records interaction signals (keyboard, mouse, app switches) while you work, to study attention and mental load.

**Project site and install guide:** https://ppp-attention-adaptive-manager.github.io/en/

This repository holds only the files to install, not the source code. They are in the [latest release](../../releases/latest).

## Consent and privacy, in short

- Taking part is voluntary. The application shows the full consent at first launch, and nothing is recorded before you agree.
- **Never recorded:** the text you type, window titles, page addresses and content, screenshots, webcam and microphone.
- **Recorded:** the type and rhythm of keys, mouse movements and clicks, app, window and tab switches, the kind of site, and your answers to the short questions.
- Your data is linked to a participant code, with no name or email: it is pseudonymised, not anonymous.
- Your sessions stay on your computer. Nothing is sent automatically: you choose the sessions to send, in an encrypted file that only the team can open.
- You can pause, stop or delete a session at any time.

This summary does not replace the consent shown in the application.

## Check a download

Download `SHA256SUMS` into the same folder. On Windows, run `Get-FileHash .\record-tool-windows-x64-setup.exe -Algorithm SHA256` in PowerShell and compare the result with the line for that file. On Linux, run `sha256sum -c SHA256SUMS --ignore-missing`. If they differ, do not install the file, and contact the team (address on the site).
