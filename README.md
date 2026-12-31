# Fichu PDF

Fichu PDF est un logiciel de bureau d’artwaï pour travailler directement sur un PDF. Vous pouvez remplir un formulaire, signer à la souris, corriger un passage ou réunir plusieurs documents. Les modifications s’exportent dans une copie, ce qui permet de conserver l’original.

**a4i PDF devient Fichu PDF.** Si vous avez installé a4i PDF, utilisez le menu « À propos » pour rechercher la mise à jour. Le programme conserve le dossier existant et les préférences. Les noms de fichiers et les commandes gardent `a4i-pdf` pour assurer la continuité des mises à jour.

## Télécharger la version de test 0.1.38-rc.26

Les téléchargements publics sont actuellement des **versions de test**. Chaque page de version fournit aussi les empreintes SHA-256 des fichiers.

| Système | Fichier à choisir |
|---|---|
| Windows x64 | [Installateur Windows](https://github.com/ArnaudArtwai/a4i-pdf-distribution/releases/download/v0.1.38-rc.26/a4i-PDF-0.1.38-rc.26-windows-x64.exe) pour une installation par utilisateur avec OCR, signature par certificat et canal de mise à jour. [Archive ZIP portable](https://github.com/ArnaudArtwai/a4i-pdf-distribution/releases/download/v0.1.38-rc.26/a4i-pdf-0.1.38-rc.26-x86_64-pc-windows-msvc.zip) pour un essai sans installation. |
| Ubuntu 24.04 et 26.04 x64 | [Paquet Debian](https://github.com/ArnaudArtwai/a4i-pdf-distribution/releases/download/v0.1.38-rc.26/a4i-pdf-0.1.38-rc.26-ubuntu-24.04-amd64.deb) à ouvrir avec le gestionnaire de logiciels. Le binaire a été vérifié avec les bibliothèques des deux versions. |
| Linux portable x86_64 | [AppImage](https://github.com/ArnaudArtwai/a4i-pdf-distribution/releases/download/v0.1.38-rc.26/a4i-pdf-0.1.38-rc.26-x86_64.AppImage) pour Ubuntu 24.04 et 26.04. L’ouverture d’un PDF a été vérifiée sous X11 sur les deux versions. |
| macOS Apple Silicon | [Ancien DMG de développement a4i PDF rc.21](https://github.com/ArnaudArtwai/a4i-pdf-distribution/releases/download/v0.1.38-rc.21/a4i-PDF-0.1.38-rc.21-macos-arm64-developpement.dmg) pour essais techniques. Ce paquet possède une signature ad hoc. Apple ne l’a pas notarisé et macOS peut en bloquer l’ouverture. |

L’installateur Windows de test ne porte pas encore de signature d’éditeur Authenticode. Windows peut donc afficher « Éditeur inconnu ». Les notes accompagnant chaque téléchargement indiquent sa version et ses conditions d’essai. [Toutes les versions](https://github.com/ArnaudArtwai/a4i-pdf-distribution/releases)

Sous Ubuntu, vous pouvez aussi lancer cette commande dans le dossier du téléchargement. APT installe les dépendances, dont OpenSSL et les modèles OCR français et anglais. Une connexion peut être nécessaire à cette étape.

```sh
sudo apt install ./a4i-pdf-0.1.38-rc.26-ubuntu-24.04-amd64.deb
```

Pour utiliser l’AppImage, ouvrez un terminal dans le dossier du téléchargement :

```sh
chmod +x a4i-pdf-0.1.38-rc.26-x86_64.AppImage
./a4i-pdf-0.1.38-rc.26-x86_64.AppImage
```

Si le montage FUSE est indisponible, ajoutez `--appimage-extract-and-run` à la commande de lancement. L’AppImage ouvre et édite les PDF sans installation. L’OCR utilise Tesseract et les modèles français ou anglais du poste. La signature par certificat utilise OpenSSL 3. Pour une mise à jour, fermez l’application et remplacez le fichier.

**Nouveautés de la rc.26.** Un formulaire pouvait afficher deux réponses après un changement de choix. La copie conserve désormais la réponse sélectionnée. Retrouvez les champs depuis Lecture ou Remplir et signer. Avant de partager un PDF à calques, vérifiez dans l’aperçu lesquels seront masqués à l’ouverture. Le destinataire peut les réactiver.

Pour convertir un fichier Office sous Windows, le complément facultatif utilise Docker Desktop en mode Linux. Le guide dans l’archive explique comment préparer l’image locale. [Télécharger le kit Office](https://github.com/ArnaudArtwai/a4i-pdf-distribution/releases/download/v0.1.38-rc.26/a4i-pdf-0.1.38-rc.26-kit-office.zip)

## Première utilisation

![Remplissage d’un formulaire avec Fichu PDF](remplissage.png)

[Voir l’accueil](accueil.png) · [Voir la lecture en thème sombre](lecture.png)

1. **Ouvrez un PDF** en le déposant dans la fenêtre. En lecture, faites défiler les pages ou cliquez sur une miniature. « Largeur de page » et « Page entière » adaptent le document à votre écran.
2. **Choisissez le geste qui vous intéresse.** Dans « Remplir et signer », cliquez sur une ligne pour écrire ou placez une signature. Dans « Modifier », sélectionnez un passage reconnu et double-cliquez dessus pour le corriger. Une page scannée peut nécessiter un OCR pour rendre son texte recherchable. La possibilité de corriger les lettres imprimées dépend de la structure du PDF.
3. **Exportez votre copie** puis rouvrez-la pour vérifier le résultat. Une signature dessinée ajoute un tracé visible. Pour permettre au destinataire de vérifier l’intégrité du fichier, utilisez la signature par certificat avec votre propre fichier .p12 ou .pfx.

L’application traite les documents sur votre appareil. La recherche de mises à jour contacte le canal de distribution. Elle lui transmet une demande de version, sans joindre vos PDF ni leurs chemins.

## Choisir les documents à garder dans les récents

Dans **Fichier › Préférences › Confidentialité**, choisissez **Aucun historique** pour que la liste reste vide, **Pendant cette session** pour la retrouver jusqu’à la fermeture, ou **Entre les sessions** pour garder les 16 derniers chemins sur le poste. Le premier lancement utilise la durée de la session. Un changement de durée efface la liste précédente.

**Fichier › Ouvrir en privé…** exclut un document des récents et des brouillons de récupération, même si vous avez activé ces options pour vos autres documents. Pensez à exporter vos modifications avant de fermer cet onglet. Le sélecteur de fichiers, le presse-papiers et le service d’impression peuvent avoir leur propre historique.

## Recevoir les mises à jour

**Windows installé.** Ouvrez « À propos », puis « Rechercher des mises à jour ». Vous pouvez aussi activer la vérification automatique, au plus une fois par jour. L’installation d’une mise à jour demande votre accord. Si vous utilisez le ZIP portable, téléchargez la nouvelle archive depuis les versions publiques.

**Ubuntu.** Pour recevoir les prochaines candidates dans le gestionnaire de mises à jour, activez le dépôt APT de test après l’installation.

```sh
sudo apt install /usr/share/a4i-pdf/a4i-pdf-archive-test.deb
sudo apt update
```

La clé de signature est limitée à ce dépôt. Son empreinte est `FEC4 3A13 90FA E918 421B 1A9B A305 1ADB 0E2E E002`. Pour quitter le canal, exécutez `sudo apt purge a4i-pdf-archive`.

## Préparer un retour de test

Indiquez le système, la version de Fichu PDF, le mode utilisé et les étapes pour reproduire le problème. Pour un décalage sur la page, précisez aussi le numéro de page et le zoom. Un exemple synthétique permet de reproduire le comportement tout en gardant vos documents personnels et certificats privés. [Site d’artwaï](https://artwai.com)

Pour diagnostiquer une page, lancez le programme avec `--debug`, par exemple `.\a4i-pdf.exe --debug` depuis le dossier du portable Windows ou `a4i-pdf --debug` sous Ubuntu. Dans le volet **Document**, ouvrez **Assistance · Diagnostic local** et choisissez **Analyser cette page**. Relisez le rapport avant de le partager. Il contient uniquement des caractéristiques techniques et des compteurs. Le prochain lancement ordinaire masque de nouveau cette commande.

Pour une nouvelle installation Windows, utilisez cette commande PowerShell. Si vous avez mis à jour a4i PDF, gardez le nom du dossier de votre installation précédente.

```powershell
& "$env:LOCALAPPDATA\Programs\artwai\Fichu PDF\a4i-pdf.exe" --debug
```
