# a4i PDF · Distribution

a4i PDF est un logiciel de bureau pour lire, remplir, modifier et signer des PDF. Les traitements de documents se font sur le poste.

## Téléchargements

La première candidate technique cible **Ubuntu 24.04 x64**. Les versions candidates sont destinées aux essais. Les paquets de production Windows et macOS seront proposés après leur signature par l’éditeur. [Versions disponibles](https://github.com/ArnaudArtwai/a4i-pdf-distribution/releases)

Pour installer le DEB, ouvrir le fichier avec le gestionnaire de logiciels ou exécuter `sudo apt install ./a4i-pdf-0.1.38-rc.3-ubuntu-24.04-amd64.deb` dans le dossier du téléchargement. L’installation ajoute OpenSSL 3, Tesseract et les modèles français et anglais. Une connexion peut être nécessaire pour obtenir les dépendances lors de cette première installation.

## Mises à jour Ubuntu

Le dépôt APT de test s’active sur demande avec `sudo apt install /usr/share/a4i-pdf/a4i-pdf-archive-test.deb`. Il utilise une clé limitée à cette source, dont l’empreinte est `FEC4 3A13 90FA E918 421B 1A9B A305 1ADB 0E2E E002`. Les mises à niveau passent ensuite par le gestionnaire de logiciels ou par APT. Pour quitter ce canal, exécuter `sudo apt purge a4i-pdf-archive`. Les documents du profil restent sur le poste.

Dans **Fichier → Mises à jour**, la recherche automatique est facultative. L’index public indique les versions disponibles pour le système et le canal choisis. Aucun document ni chemin de fichier n’est joint à cette demande.
