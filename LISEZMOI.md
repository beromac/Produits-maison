# Fait Maison : mise en ligne et installation

## 1. Mettre en ligne sur GitHub (une seule fois)
1. Créez un compte gratuit sur github.com.
2. Bouton « + » > New repository. Nom : fait-maison. Choisissez **Public**, puis Create repository.
3. Cliquez sur « uploading an existing file », glissez **tous les fichiers décompressés** (pas le zip), puis Commit changes.
4. Settings > Pages > Source : « Deploy from a branch », branche **main**, dossier **/ (root)**, Save.
5. Attendez quelques minutes. Votre adresse : https://VOTRE-NOM.github.io/fait-maison/

## 2. Installer
- **Android** (Chrome) : ouvrir l'adresse > menu ⋮ > Installer l'application (ou Ajouter à l'écran d'accueil).
- **iPhone / iPad** (Safari) : ouvrir l'adresse > bouton Partager > Sur l'écran d'accueil.
- **PC** (Chrome ou Edge) : icône d'installation dans la barre d'adresse.
- **Mac** : Safari > Fichier > Ajouter au Dock, ou Chrome comme sur PC.

## 3. Mises à jour
Modifiez un fichier sur GitHub (crayon), puis Commit changes. Après quelques minutes, chaque appareil
reçoit la nouveauté à la prochaine ouverture avec internet. Hors ligne, la dernière version reste disponible.
Les favoris restent propres à chaque appareil.

## Ajouter une recette
Dans recettes.json, copiez un bloc {...}, collez-le avant le ] final avec une virgule entre les blocs.
c = catégorie, z = sous-catégorie, n = nom, i = ingrédients, e = étapes, k = conservation, a = précautions.
