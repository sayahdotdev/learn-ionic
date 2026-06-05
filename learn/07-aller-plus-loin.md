# Aller plus loin

Serene est fonctionnelle, mais une application ne s'arrête pas à son
développement. Ce chapitre couvre la mise en production, le déploiement
sur les stores, et les ressources pour continuer à apprendre.

## Compilation de production

La commande suivante compile l'application avec les optimisations de
production :

```shell
$ ionic build --prod
```

Cette compilation produit un dossier `www/` contenant des fichiers
minifiés, sans source maps, et avec le _tree-shaking_ appliqué.

| Optimisation | Effet |
|-------------|-------|
| Minification | Taille réduite de 60 % en moyenne |
| _Tree-shaking_ | Code mort éliminé |
| _Budgets_ | Vérification de la taille des bundles |
| AoT compilation | Template compilé en JavaScript pur |

Le résultat se trouve dans `www/` et peut être servi par n'importe quel
serveur HTTP.

## Progressive Web App

Ionic produit automatiquement une PWA (Progressive Web App). Une PWA
est un site web qui se comporte comme une application native.

Pour activer les fonctionnalités PWA, ajoutez un _service worker_ et un
fichier `manifest.json`. Ionic s'appuie sur Angular Service Worker.

```shell
$ ng add @angular/pwa
```

Cette commande ajoute :

- `ngsw-config.json` — configuration du service worker.
- `manifest.webmanifest` — icônes, nom, thème.
- `src/assets/icons/` — icônes PWA aux différentes résolutions.

Une fois déployée, l'utilisateur peut :

- Ajouter Serene à son écran d'accueil (iOS/Android).
- Lancer l'application sans connexion internet.
- Recevoir des notifications push (optionnel).

## Icônes de l'application

Chaque plateforme exige des icônes dans des formats et des tailles
spécifiques. Trois contextes sont à considérer.

### Favicon (navigateur)

Le _favicon_ est l'icône affichée dans l'onglet du navigateur.
Historiquement au format `.ico`, il est aujourd'hui possible d'utiliser
du SVG.

```html
<link rel="icon" type="image/svg+xml" href="assets/icon/icon-source.svg" />
```

Avantages du SVG :

- Une seule source pour toutes les résolutions.
- S'adapte parfaitement (écrans Retina, onglets, marque-pages).
- Supporté par tous les navigateurs modernes.

Pour iOS Safari, un fichier spécifique est nécessaire :

```html
<link rel="apple-touch-icon" href="assets/icon/apple-icon-180.png" />
```

Ce fichier doit être un PNG de 180×180 pixels. Apple n'utilise pas le
SVG pour cet usage.

### Icônes PWA

La commande `ng add @angular/pwa` génère un dossier
`src/assets/icons/` contenant des PNG aux tailles requises par le
_manifest_ de la PWA :

| Usage | Taille |
|-------|--------|
| Générique | 192×192 |
| Grand écran | 512×512 |

Ces icônes sont déclarées dans `manifest.webmanifest` et utilisées par
le système lorsque l'utilisateur ajoute l'application à son écran
d'accueil.

### Icônes natives (Android)

Android utilise un système de _mipmaps_ : chaque densité d'écran
possède son propre dossier de ressources.

| Qualificateur | Densité | Taille de l'icône |
|---------------|---------|-------------------|
| `mdpi` | 160 dpi | 48×48 |
| `hdpi` | 240 dpi | 72×72 |
| `xhdpi` | 320 dpi | 96×96 |
| `xxhdpi` | 480 dpi | 144×144 |
| `xxxhdpi` | 640 dpi | 192×192 |

Le Google Play Store demande en plus une icône source au format PNG
de **512×512 pixels**.

### Icônes natives (iOS)

iOS utilise un _catalogue d'icônes_ (_Asset Catalog_) dans le projet
Xcode. Le fichier `Assets.xcassets/AppIcon.appiconset/Contents.json`
définit toutes les tailles requises :

| Usage | Taille |
|-------|--------|
| Notification | 20×20 |
| Settings | 29×29 |
| Spotlight | 40×40 |
| App (écran d'accueil) | 60×60 |
| App Store | 1024×1024 |

Chaque taille existe en versions 1× et 2× (×3 pour certaines).

### Génération des icônes

Deux méthodes s'offrent à vous.

**Méthode automatique (recommandée).** La commande `npx cap resources`
génère toutes les tailles pour Android et iOS à partir d'un fichier
source unique. Elle nécessite un compte Ionic gratuit.

```shell
$ npx cap resources
```

**Méthode manuelle.** Générez les fichiers un par un avec un outil de
conversion d'image.

```shell
# Avec rsvg-convert (librsvg)
$ rsvg-convert -w 1024 -h 1024 logo.svg -o icon.png

# Avec ImageMagick
$ convert -background none logo.svg -resize 1024x1024 icon.png

# Avec sharp (Node.js)
$ node -e "require('sharp')('logo.svg').resize(1024,1024).png().toFile('icon.png')"
```

### Ce que nous avons fait pour Serene

Le logo de Serene est un fichier SVG placé dans
`src/assets/logo.svg`. Il représente un carré aux angles arrondis
contenant l'icône `flower-2` de Lucide.

Ce fichier a servi à générer :

- `src/assets/icon/icon-source.svg` — favicon SVG pour le navigateur (fond blanc cassé).
- `src/assets/icon/icon.png` — icône 1024×1024 pour Android et iOS.
- `src/assets/icon/apple-icon-180.png` — icône 180×180 pour iOS.
- `src/assets/icon/favicon-32.png` — favicon PNG (fallback navigateur).
- `src/assets/icon/apple-icon-180.png` — icône 180×180 pour iOS.

## Packaging natif avec Capacitor

Capacitor transforme l'application web en projet natif.

### Android

```shell
$ ionic build
$ npx cap add android
$ npx cap copy
$ npx cap open android
```

Capacitor génère un projet Android Studio complet. Vous pouvez :

- Modifier le nom de l'application dans `android/app/src/main/res/values/strings.xml`.
- Changer l'icône dans `android/app/src/main/res/mipmap-*/`.
- Compiler un APK ou un AAB depuis Android Studio.

### iOS

```shell
$ ionic build
$ npx cap add ios
$ npx cap copy
$ npx cap open ios
```

Le projet Xcode s'ouvre automatiquement. Depuis Xcode :

1. Sélectionnez un _team_ de développement dans les _signing capabilities_.
2. Choisissez un simulateur ou un appareil physique.
3. Compilez et exécutez.

## Publication sur les stores

Avant de soumettre, vous devez posséder un compte développeur. Les deux
plateformes facturent un abonnement.

| Plateforme | Coût | Particularité |
|------------|------|---------------|
| Google Play | 25 $, unique | Paiement unique, compte valable à vie |
| Apple App Store | 99 $ / an | Renouvellement obligatoire chaque année |
| Apple Enterprise | 299 $ / an | Déploiement interne, pas sur l'App Store |

Apple impose en outre l'utilisation d'un **Mac** avec Xcode (versions
récentes uniquement). Il n'existe pas de contournement officiel pour
générer les binaires iOS depuis Windows ou Linux.

Un **numéro fiscal** ou un **compte bancaire** est requis par les deux
stores, même pour une application gratuite, afin de percevoir les
ventes ou de vérifier votre identité.

### Google Play Store

**Versions Android.** La compatibilité est définie par trois paramètres
dans `android/app/build.gradle` :

| Paramètre | Rôle | Valeur recommandée (2026) |
|-----------|------|---------------------------|
| `minSdkVersion` | Version minimale supportée | 23 (Android 6.0) |
| `targetSdkVersion` | Version cible | 35 (Android 15) |
| `compileSdkVersion` | SDK de compilation | 35 (Android 15) |

Un `minSdkVersion` trop bas augmente le nombre d'appareils
potentiels mais vous oblige à gérer des API obsolètes. À l'inverse,
un `minSdkVersion` trop haut réduit votre audience. Les 5 % d'appareils
les plus anciens représentent généralement moins de 1 % des
installations.

**Formats d'export.** Android Studio peut produire plusieurs formats :

| Format | Usage |
|--------|-------|
| APK (debug) | Tests et développement |
| APK (release) | Distribution directe (ancienne méthode) |
| AAB (Android App Bundle) | Format recommandé pour le Play Store |
| APK split | Un APK par architecture (arm64-v8a, armeabi-v7a, x86_64) |

Le format AAB est désormais exigé par le Play Store. Google génère
automatiquement les APK optimisés pour chaque appareil à partir de
votre AAB.

**Signature du code.** Avant de soumettre, vous devez signer votre
application avec une _keystore_.

```shell
# Générer une keystore
$ keytool -genkey -v -keystore serene.keystore -alias serene \
  -keyalg RSA -keysize 2048 -validity 10000

# Signer un AAB
$ jarsigner -keystore serene.keystore app-release.aab serene
```

Google propose aussi **Play App Signing** : vous confiez votre clé de
signature à Google, qui gère la signature à votre place. C'est plus
sûr et recommandé.

**Fiche Play Console.** Pour soumettre, vous devez fournir :

| Élément | Format |
|---------|--------|
| Screenshots (téléphone) | 2 à 8 captures, minimum 1 |
| Screenshots (tablette) | Facultatif, 2 à 8 |
| Icône 512×512 | PNG |
| Description courte | 80 caractères max. |
| Description longue | 4 000 caractères max. |
| Catégorie | Application → Santé et bien-être |
| Classement du contenu | Questionnaire PEGI / ESRB |
| Politique de confidentialité | URL fonctionnelle (HTML ou PDF) |

**Délais et validation.** La publication prend généralement de
quelques heures à 1 jour ouvré pour le Play Store. Google vérifie
automatiquement la conformité technique, puis un examen humain peut
avoir lieu dans certains cas (première publication, mise à jour
sensible).

### Apple App Store

**Versions iOS.** La cible de déploiement se configure dans Xcode
(project settings → _iOS Deployment Target_).

| Version iOS | Appareils compatibles |
|-------------|----------------------|
| iOS 16 | iPhone 8 / X / SE (2ᵉ gén) et plus récents |
| iOS 17 | iPhone XS / XR / SE (2ᵉ) et plus récents |
| iOS 18 | iPhone 15 / 16 Pro et plus récents |

Un `Deployment Target` à iOS 16 couvre la quasi-totalité des appareils
en usage actif. iOS 18 est encore trop récent et exclut une partie
significative du parc.

**Appareils supportés.** L'application peut cibler :

- **Universal** — iPhone + iPad (recommandé).
- **iPhone uniquement** — si l'interface iPad n'est pas justifiée.
- **iPad uniquement** — cas rare.

Capacitor gère le responsive automatiquement, mais vérifiez le rendu
sur tablette avant de soumettre.

**Signature du code.** Apple utilise un système de certificats et de
profils de provisionnement. Xcode simplifie la gestion :

1. Connectez votre compte développeur dans Xcode (`Settings → Accounts`).
2. Dans les _Signing & Capabilities_ du projet, cochez
   _Automatically manage signing_.
3. Xcode génère et télécharge les certificats nécessaires.
4. Pour la distribution : `Product → Archive → Distribute App`.

**Fiche App Store Connect.** Les informations à fournir :

| Élément | Format |
|---------|--------|
| Screenshots 6,5″ | 5 à 10 captures pour iPhone |
| Screenshots 5,5″ | 5 à 10 captures pour iPhone (facultatif) |
| Screenshots iPad | 5 à 10 captures (facultatif, recommandé) |
| Description | 4 000 caractères max. |
| Mots-clés | 100 caractères max., séparés par des virgules |
| URL de support | Page web fonctionnelle |
| URL politique de confidentialité | Page web fonctionnelle |
| Catégorie | Lifestyle, Health & Fitness, etc. |

**Revue et critères de refus.** Apple examine **chaque soumission**
manuellement. Les motifs de refus les plus fréquents :

L'application plante au lancement.
L'application demande un login sans fournir de compte de démonstration.
L'interface est incomplète ou contient des textes d'exemple non
traduits.
L'application utilise des API privées ou non documentées.
La politique de confidentialité est absente ou invalide.

**Délais.** La validation prend généralement 24 à 48 heures, mais
peut s'étendre à 7 jours ou plus lors des périodes de forte charge
(début d'année, avant Noël, après la WWDC).

### Frais supplémentaires

Au-delà du compte développeur, prévoyez les coûts suivants :

- **Hébergement** de la politique de confidentialité (gratuit avec
  GitHub Pages, Netlify, Vercel).
- **Nom de domaine** (optionnel, environ 10–15 € / an).
- **Commissions sur les ventes** : Apple et Google prélèvent 30 % sur
  les achats intégrés et les téléchargements payants (15 % pour les
  développeurs réalisant moins de 1 million de dollars de chiffre
  d'affaires annuel via le store).

## Prérequis pour un déploiement réussi

Avant de soumettre, vérifiez les points suivants :

- **Icônes.** Voir la section dédiée plus haut. Chaque plateforme a ses
  contraintes de format et de taille.
- **Splash screen.** Personnalisez l'écran de démarrage.
- **Nom de l'application.** Cohérent sur toutes les plateformes.
- **Politique de confidentialité.** Obligatoire sur les deux stores si
  l'application collecte des données.
- **Tests.** Testez sur un appareil physique avant soumission.

## Veille technologique

Ionic et Angular évoluent rapidement. Voici comment rester informé.

### Sites officiels

| Ressource | Description |
|-----------|-------------|
| [ionic.io](https://ionic.io) | Site officiel d'Ionic (EN) |
| [blog.ionic.io](https://blog.ionic.io) | Annonces, mises à jour (EN) |
| [angular.io](https://angular.io) | Documentation officielle (EN) |
| [capacitorjs.com](https://capacitorjs.com) | Documentation Capacitor (EN) |
| [stenciljs.com](https://stenciljs.com) | Compilateur de composants (EN) |

### Communauté

- [Ionic Forum](https://forum.ionicframework.com) — entraide et questions
  techniques. (EN)
- [Discord Ionic](https://discord.gg/ionic) — chat en direct avec la
  communauté. (EN)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/ionic) —
  questions et réponses. (EN)

### Contenus francophones

| Ressource | Description |
|-----------|-------------|
| [Developpez.com](https://ionic.developpez.com) | Tutoriels et cours |
| [Grafikart](https://grafikart.fr/tutoriels/ionic) | Tutoriels vidéo |
| [YouTube — Angular en français](https://www.youtube.com/@Angularenfrancais) | Chaîne dédiée Angular |
| [OpenClassrooms](https://openclassrooms.com) | Parcours sur le développement mobile |

### Newsletters

- **Ionic Newsletter** — [ionic.io/newsletter](https://ionic.io/newsletter) (EN)
- **Angular Weekly** — [angular.io](https://angular.io) (EN)
- **This Week in Angular** — [thisweekinangular.com](https://thisweekinangular.com) (EN)

## Conseils pour la suite

1. **Ajoutez des notifications.** Les rappels de méditation sont une
   fonctionnalité très demandée. Utilisez `@capacitor/local-notifications`.

2. **Synchronisation cloud.** Pour sauvegarder les sessions sur
   plusieurs appareils, utilisez Supabase ou Firebase Firestore.

3. **Widget iOS.** Un widget _Today_ affichant le streak motive les
   utilisateurs à méditer chaque jour.

4. **Intégration Apple Health / Google Fit.** Enregistrez les sessions
   de méditation dans l'application Santé du téléphone.

5. **Mode guidé.** Ajoutez des sessions audio guidées avec des
   instructions pas à pas.

6. **Thèmes additionnels.** Proposez des variantes de couleurs tout en
   respectant la philosophie monochrome.

7. **Courbe d'apprentissage.** Explorez la migration vers Angular avec
   les Signaux (`signal()`, `computed()`, `effect()`) pour une gestion
   d'état plus fine.

## Exercice

1. Déployez Serene sur un service de _hosting_ statique (Vercel,
   Netlify, Firebase Hosting). Testez le fonctionnement en PWA.
2. Ajoutez `@capacitor/local-notifications` et créez un rappel de
   méditation quotidien.
3. Remplacez `localStorage` par `@capacitor/preferences` pour une
   persistance native sur iOS et Android.
