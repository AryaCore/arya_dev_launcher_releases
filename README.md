# Arya Dev Launcher pour Windows

[Télécharger la dernière version portable](https://github.com/AryaCore/arya_dev_launcher_releases/releases/latest)

Choisis le fichier **Arya-Dev-Launcher-Portable-….zip** dans les fichiers de la release. Windows x64 et Microsoft Edge WebView2 sont requis.

1. Extrais l’archive dans un dossier accessible en écriture.
2. Conserve `portable.flag` à côté de `arya_dev_launcher.exe` et ouvre l’application.
3. Dans **Réglages**, sélectionne le dossier du serveur et active les services utiles.

Le guide **LIRE-MOI.txt** explique la vérification des chemins, le pont RedM et l’intégration facultative de Codex. L’historique et les réglages sont conservés dans **data**. Garde ce dossier privé.

## Vérification du téléchargement

Dans PowerShell, exécute `Get-FileHash -Algorithm SHA256` suivi du chemin du ZIP et compare l’empreinte au fichier `.zip.sha256` de la même version.

## Mises à jour

Depuis la v1.8.0, ouvre **Réglages → Mises à jour**. Le launcher vérifie le ZIP avant d’installer son nouvel exécutable. Pour actualiser le pont RedM ou le modèle de skill, consulte le guide du nouveau ZIP. Les archives de code source générées par GitHub contiennent uniquement les fichiers du dépôt de distribution.

**Si la v1.8.0 ou la v1.8.1 indique « Descripteur non valide » (erreur 6)**, prévois une interruption des services. Quitte complètement le launcher avec **Quitter le launcher**. Rouvre-le, laisse les services arrêtés et lance immédiatement **Réglages → Mises à jour → Vérifier les mises à jour → Mettre à jour**. Après cette mise à jour, redémarre les services souhaités. À partir de la v1.8.2, le launcher peut se relancer après avoir fermé les consoles.
