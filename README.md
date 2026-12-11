# HydroSoug

Achats, stock et ventes de produits de plomberie (Sidi Bel Abbès). Application web en français et en arabe, conçue pour être convertie en application Android.

## Lancer sur PC
Ouvrez `www/index.html` dans Chrome ou Edge (double-clic). Aucune installation, **aucune connexion internet nécessaire** : polices, bibliothèque Excel et photos sont dans le dossier.
Le bouton **العربية / Français** change la langue (l’arabe s’affiche de droite à gauche).

## Affichage (téléphone et PC)
- **Une seule langue à la fois** : français ou arabe (de droite à gauche). Le petit bouton **AR / FR** de la barre du haut change la langue (il affiche la langue vers laquelle on bascule). Les noms de produits suivent la langue choisie.
- **Téléphone** : barre du haut compacte (bouton ☰, nom de l’écran, bouton de langue) et **menu latéral** qui glisse depuis le côté (à gauche en français, à droite en arabe). Il se ferme en choisissant un écran, en touchant à côté ou avec la touche Échap.
- **PC** : le menu reste affiché à gauche (à droite en arabe).
- **Pas de catégories** : les produits sont retrouvés par nom, référence, code-barres, matière ou diamètre.
- Filtres repliables (« Filtres (2) » indique le nombre de filtres actifs).

## Tableau de bord (écran d’accueil)
L’application s’ouvre sur le **tableau de bord** (réglable : *Données et sauvegarde* > *Écran de démarrage*). De haut en bas :
- **Actions rapides** : Nouvelle vente, Scanner, Saisir un prix.
- **Période** : Aujourd’hui / 7 jours / Ce mois, puis 4 chiffres : **ventes**, **tickets**, **articles vendus**, **bénéfice estimé** (calculé seulement sur les lignes dont le prix d’achat est connu).
- **À surveiller** (seulement s’il y a quelque chose) : panier en cours, produits vendus sans prix d’achat, produits en stock négatif (si vous suivez votre stock), sauvegarde ancienne.
- **Graphique des ventes des 7 derniers jours**, **produits les plus vendus** de la période, **derniers tickets**.
- **Accès rapide** : tuiles Catalogue, Fournisseurs, Ventes, Inventaire, Paramètres, et Achats, Finances, Statistiques (grisées « Bientôt » tant que ces écrans n’existent pas).
Les chiffres suivent le mode actif (Simulation ou Réel). Les ventes et le stock sont masqués en « mode simple ».

## Catalogue (écran Produits)
- **Fiche produit** : code (P001…), désignation (français et arabe), **catégorie** et **sous-catégorie** (facultatives), **marque / origine**, diamètre, **PN**, matière, unité, code-barres, photo, **prix de référence (estimé)**, prix de vente, marge souhaitée, **stock minimum**. Seules la désignation et l’unité sont nécessaires ; le formulaire est organisé en sections repliables.
- **Catégories** : liste modifiable (*Produits* > *Filtres* > *Gérer les catégories*) : ajouter, renommer, supprimer. Vos 8 catégories de départ (PEHD, PVC / PVC pression, PPR, Fonte ductile, Acier, Vannes & robinetterie, Raccords & accessoires, Pompes & équipements) + Sanitaire, Chauffage, Réservoirs, Gaz. Supprimer une catégorie ne supprime aucun produit. Le champ **Marque / origine** distingue les origines à l’intérieur d’une même catégorie.
- **Filtres** : catégorie, matière, diamètre, PN, marque, favoris seulement, afficher les produits archivés. Recherche par désignation, code, code-barres ou marque.
- **Favori** (★) : les favoris passent en premier dans la liste « Choisir un produit » de la caisse.
- **Archiver** au lieu de supprimer : un produit archivé disparaît de la caisse, des suggestions et des listes (sauf si « afficher les archivés »), mais son historique reste.
- **Stock minimum** : un produit au stock minimum ou en dessous est signalé sur sa fiche, dans la liste, dans l’écran Stock et sur le tableau de bord (si vous suivez votre stock).
- **Excel** : le classeur contient les colonnes Catégorie, Sous-catégorie, Marque / origine, PN, Stock minimum, Favori, Statut ; l’import et l’export les reprennent.
- Pas encore : plusieurs photos par produit (limite de stockage du téléphone, étape B).

## Deux modes : Simulation et Réel
L’application garde deux espaces de données **séparés**. Le choix se fait en haut du menu ☰ ; une pastille (**SIMULATION** en orange, **RÉEL** en vert) reste visible dans la barre du haut, et les tickets de la simulation portent la mention « SIMULATION ».
- **Simulation** (mode d’origine, vos données d’essai actuelles) : ventes, stock, tickets et inventaires d’essai. Bouton **Réinitialiser les essais** (Données et sauvegarde) : efface ventes, stock et inventaires et garde le catalogue et les prix relevés.
- **Réel** : créé au premier passage, avec une **copie du catalogue** (produits, codes-barres, photos, fournisseurs) **et des prix relevés** de la simulation. Aucune vente, aucun stock ni inventaire n’est copié : le stock réel démarre à zéro. Tant que le mode Réel n’a ni vente, ni stock, ni inventaire, un bouton permet de le **recopier à nouveau** depuis la simulation.
- Les deux modes évoluent ensuite séparément (un produit ajouté dans l’un n’apparaît pas dans l’autre).
- **Communs aux deux** : la langue et le « mode simple ».
- **Sauvegardes** : les fichiers portent le mode dans leur nom (`..._simulation_...`, `..._reel_...`) ; une sauvegarde ne se restaure que dans son mode. Les exports Excel portent aussi le mode.

## Fonctions
- **Caisse (onglet Ventes, premier écran à l’ouverture)** : comme à la caisse d’un commerce, avec deux façons d’ajouter un produit : le bouton **Scanner** (caméra ou lecteur externe) ou le bouton **Choisir un produit** (liste de tous les produits avec recherche ; un clic ajoute 1, la quantité déjà prise s’affiche). On peut aussi taper un code-barres ou un nom. Le produit s’ajoute au panier avec son prix et sa quantité, et chaque nouveau scan ajoute 1. On modifie prix et quantité, on retire une ligne. **Si le produit n’existe pas**, on le crée sur place (nom et prix de vente, avec le code scanné) ou on associe le code à un produit existant. « Valider la vente » enregistre le **ticket** (liste des produits, prix, **total**) : impression, partage (WhatsApp, e-mail), export Excel, annulation. La vente n’est jamais bloquée par le stock (un avertissement s’affiche). Le prix proposé est le prix de vente du produit, sinon le prix estimatif.
- Fonctionne sans internet.
- **Produits** : recherche par nom (français ou arabe) ou référence ; filtres par catégorie, matière et diamètre ; l’unité (ML, U, KG) s’affiche à côté du diamètre ; le dernier prix d’achat et sa date s’affichent dans la liste.
- **Fiche produit** (toucher un produit) : informations, dernier prix d’achat, prix le plus bas, tableau de comparaison des fournisseurs, prix de vente, historique des prix, photo.
- **Prix d’achat** : un relevé = produit, fournisseur, prix d’achat, date, remarques (facultatif). Un nouveau prix s’ajoute, l’ancien reste dans l’historique ; hausses et baisses sont indiquées.
- **Prix de vente** : séparé des prix des fournisseurs. Vous le fixez dans la fiche du produit, ou vous indiquez une marge (%) et l’application suggère un prix à partir du meilleur prix d’achat.
- **Comparer** : meilleur prix d’achat de chaque produit et écart entre fournisseurs.
- **Magasins** : ajout et modification, bouton d’appel.
- **Stock et Ventes** : visibles par défaut (entrées de stock, ventes avec bénéfice estimé). L’option « Mode simple » (Données et sauvegarde) permet de les masquer ; aucune donnée n’est perdue.
- **Inventaire par code-barres** (onglet Stock > Inventaire) : choisissez le dépôt et l’équipe, scannez les articles, l’application compte et affiche l’écart avec le stock théorique. Un code inconnu peut être associé à un produit existant ou donner un nouveau produit. À la validation, le stock peut être mis à jour avec les quantités comptées. Export Excel et partage (WhatsApp, e-mail) de l’inventaire ; historique des inventaires.
- **Catalogue de départ de 155 produits** courants en Algérie (tubes PPR, PEHD, PVC, raccords, robinetterie, sanitaire, chauffage, pompes, citernes, gaz) avec nom arabe, unité, photo (illustration) et **prix estimatif** (sans catégories). Les prix estimatifs sont des **ordres de grandeur non vérifiés** du prix courant du marché : ils s’affichent avec « ≈ » et « estimé » tant qu’aucun prix réel n’est relevé. Modifiez-les dans la fiche du produit ou dans la colonne « Prix estimatif (DA) » du classeur.
- **Étiquettes code-barres** (Données et sauvegarde > Étiquettes code-barres, ou bouton sur la fiche produit) : Code 128 ou QR code, 3 ou 4 étiquettes par ligne (A4), nom arabe et prix de vente en option, copies par produit, recherche des produits à cocher, impression ou PDF. Le code imprimé est le code-barres du produit, sinon sa référence.
- Français et arabe (de droite à gauche).

## Utiliser sur le téléphone (saisie des prix en magasin)
Onglet **Prix** = relevé en magasin : choisissez le magasin une fois, cherchez le produit, tapez le prix, **Enregistrer et suivant**. L’application indique la hausse ou la baisse par rapport au dernier relevé de ce fournisseur.

Pour installer l’application sur Android (gratuit, sans Android Studio) :
1. Créez un compte gratuit sur github.com, puis un dépôt public nommé `hydrosoug`.
2. Envoyez-y **le contenu du dossier `www`** (glisser-déposer les fichiers et dossiers dans la page « Upload files »). `index.html` doit être à la racine du dépôt.
3. Dépôt > Settings > Pages > Branch : `main`, dossier `/ (root)` > Save. Après quelques minutes, l’adresse est `https://VOTRE-NOM.github.io/hydrosoug/`.
4. Ouvrez cette adresse dans Chrome sur le téléphone (avec internet, une première fois), puis menu ⋮ > **Installer l’application**. Ensuite elle s’ouvre comme une application et fonctionne sans internet.
Le dépôt est public : n’y mettez que ce dossier (produits et coordonnées de magasins de départ). Vos prix, ventes et photos ajoutées restent sur le téléphone.

**Les données restent sur chaque appareil** (téléphone, PC). Pour les passer de l’un à l’autre : *Données et sauvegarde* > **Partager la sauvegarde** (WhatsApp, e-mail) puis **Restaurer** sur l’autre appareil, ou **Exporter vers Excel** / **Importer un classeur Excel**. Une alerte rappelle de sauvegarder quand la dernière sauvegarde date de plus de 7 jours.

## Codes-barres et inventaire
- Chaque produit peut avoir un **code-barres** (fiche produit > Modifier, ou colonne « Code-barres » du classeur Excel). Sans code-barres, la **référence** (P001) sert de code : on peut l’imprimer en étiquette Code 128 ou QR.
- Lecture : bouton **Scanner avec la caméra** (téléphone : adresse https ou application installée), **lecteur externe** Bluetooth ou USB (il tape le code dans le champ puis Entrée), ou saisie à la main.
- Option « Chaque scan ajoute 1 » : décochez-la pour saisir une quantité après chaque scan.
- Le stock théorique est figé au premier comptage de chaque article ; l’écart = compté − théorique. Un inventaire validé n’est plus modifiable.
- Le dépôt et l’équipe sont des étiquettes de l’inventaire ; le stock reste global (un seul stock par produit).

## Mettre à jour l’application sans perdre vos données
Vos données restent dans le navigateur. Quand vous remplacez les fichiers par une nouvelle version, ouvrez l’application : le **catalogue de départ** (155 produits) est fusionné automatiquement avec vos données : les produits manquants sont ajoutés, vos prix, stocks, photos et modifications ne sont pas touchés. Si un produit créé par vous portait une référence réservée au catalogue, il reçoit une nouvelle référence et ses prix, mouvements de stock et inventaires suivent.
Bouton manuel : *Données et sauvegarde* > **Mettre à jour le catalogue**. Si les anciens fichiers s’affichent encore (installation sur téléphone), fermez puis rouvrez l’application une ou deux fois.

## Photos
Le dossier `www/photos/` contient une image par produit (155), nommée avec sa référence (`P001.png`).
Ce sont des illustrations proposées : remplacez-les par vos photos en gardant le même nom (voir `www/photos/LISEZ-MOI.txt`).
Le nom du fichier d’un produit est aussi dans la colonne « Photo (fichier) » du classeur Excel.

## Structure (une responsabilité par fichier)
| Fichier | Rôle |
|---|---|
| `www/js/seed.js` | produits et fournisseurs de départ (premier lancement seulement) |
| `www/js/i18n.js` | tous les textes, en français et en arabe |
| `www/js/storage.js` | **stockage** : seul fichier à remplacer pour Android |
| `www/js/store.js` | logique métier : produits, prix, stock, ventes |
| `www/js/views.js` | écrans |
| `www/js/app.js` | démarrage et boutons |
| `www/js/excel.js` | import et export Excel (mêmes feuilles que Gestion_Hydraulique.xlsx) |
| `www/js/backup.js` | sauvegarde et restauration (fichier .json) |
| `www/js/labels.js` | génération des codes (Code 128, QR) pour les étiquettes |
| `www/js/scanner.js` | lecteur de codes-barres par la caméra (lecteur natif, sinon ZXing local) |
| `www/js/photos.js` | choix de la photo affichée, réduction des photos ajoutées |
| `www/photos/` | images des produits (réf. + .png) |

## Travailler avec Excel
1. Dans `Gestion_Hydraulique.xlsx`, saisissez vos prix d’achat dans la feuille **Prix** (réf. produit, réf. fournisseur, prix d’achat, date, remarques). Le prix de vente et la marge se saisissent dans la feuille **Produits** (colonnes K et L).
2. Dans l’application : **Données et sauvegarde**, puis **Importer un classeur Excel**.
3. Les prix déjà présents ne sont pas dupliqués. Produits (avec nom arabe, unité et photo) et fournisseurs ajoutés dans le classeur sont importés aussi.
4. **Exporter vers Excel** produit les mêmes feuilles : vous pouvez corriger dans Excel puis réimporter.

## Convertir en application Android (plus tard)
Prérequis : Node.js et Android Studio.
```
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor/preferences
npx cap init HydroSoug dz.hydrosoug.app --web-dir=www
npx cap add android
npx cap sync
npx cap open android
```
À adapter avant la publication :
1. `storage.js` : lire et écrire avec `Preferences` (Capacitor) ou SQLite, en gardant `load()` et `save()`.
2. `excel.js` et `backup.js` : enregistrer les fichiers avec les plugins Filesystem et Share.
3. `photos.js` : ajouter le plugin Camera pour prendre la photo directement.
4. Icône : remplacer `icon.svg` par des icônes PNG (512 px).
