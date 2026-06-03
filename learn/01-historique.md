# Histoire et contexte

Avant d'écrire la première ligne de code, il est utile de comprendre d'où
vient Ionic, ce qui le distingue des autres solutions du marché, et dans
quel contexte il s'inscrit.

## Origines d'Ionic

Ionic est un framework open source de développement d'applications mobiles
hybrides. Il a été créé en 2013 par **Max Lynch**, **Ben Sperry** et
**Adam Bradley** de la société *Drifty Co.* (aujourd'hui Ionic). La
première version stable (Ionic 1) est sortie en 2015. Elle reposait sur
AngularJS et Apache Cordova.

L'idée fondatrice était simple : permettre aux développeurs web de
construire des applications mobiles avec les technologies qu'ils
connaissent déjà — HTML, CSS et JavaScript — sans avoir à apprendre un
langage natif comme Java (Android) ou Swift (iOS).

Depuis, Ionic a connu plusieurs évolutions majeures :

| Version | Année | Changement principal |
|---------|-------|---------------------|
| 1.x | 2015 | AngularJS + Cordova |
| 2.x | 2016 | Angular (2+) + Cordova |
| 3.x | 2017 | Support de PWA |
| 4.x | 2019 | Indépendance du framework |
| 5.x | 2020 | Composants modernisés |
| 6.x | 2021 | Darks mode natif, React/Vue supports |
| 7.x | 2023 | Ionic CLI refondue, Capacitor 5 |
| 8.x | 2024 | Angular 17+ support, Capacitor 6 |

## Architecture technique

Ionic repose sur deux piliers complémentaires.

### Stencil

Depuis la version 4, les composants Ionic sont écrits avec
**Stencil**, un compilateur développé par Ionic. Stencil produit des
*web components* standards. [^stencil] Ces composants s'intègrent dans
n'importe quel framework (Angular, React, Vue) ou même sans framework.

[^stencil]: Stencil génère du JavaScript standard (Custom Elements v1).
  Il n'est pas nécessaire de l'installer pour utiliser Ionic ; il sert
  uniquement à la fabrication des composants eux-mêmes.

### Capacitor

**Capacitor** est le successeur de Cordova. C'est un pont natif qui
permet à une application web d'accéder aux fonctionnalités du téléphone
(appareil photo, GPS, stockage, notifications, etc.).

| Caractéristique | Cordova | Capacitor |
|----------------|---------|-----------|
| Architecture | Plugin WebView | Plugin natif (iOS/Android) |
| Support PWA | Partiel | Natif |
| Mise à jour | Manuel | Via npm |
| Débogage | Console | Chrome DevTools + Xcode/Android Studio |

Capacitor traite chaque projet comme une application native. Les plugins
sont de véritables bibliothèques Swift/Kotlin, pas des *proxys*
JavaScript. Cela améliore la fiabilité et la maintenance.

### Fonctionnalités natives accessibles

Capacitor fournit une trentaine de plugins officiels couvrant la plupart
des besoins d'une application mobile. Chaque plugin expose une API
unifiée dont l'implémentation varie selon la plateforme.

| Plugin | Accès à | iOS | Android | Web |
|--------|---------|-----|---------|-----|
| `@capacitor/camera` | Appareil photo, galerie | ✅ | ✅ | ✅ |
| `@capacitor/geolocation` | GPS, position | ✅ | ✅ | ✅ |
| `@capacitor/local-notifications` | Notifications locales | ✅ | ✅ | ✅ |
| `@capacitor/push-notifications` | Notifications push | ✅ | ✅ | ❌ |
| `@capacitor/haptics` | Vibrations, retour haptique | ✅ | ✅ | ❌ |
| `@capacitor/motion` | Accéléromètre, gyroscope | ✅ | ✅ | ✅ |
| `@capacitor/network` | État réseau, type de connexion | ✅ | ✅ | ✅ |
| `@capacitor/battery` | Niveau de batterie | ✅ | ✅ | ✅ |
| `@capacitor/share` | Partager vers d'autres applications | ✅ | ✅ | ✅ |
| `@capacitor/filesystem` | Lecture et écriture de fichiers | ✅ | ✅ | ❌ |
| `@capacitor/preferences` | Stockage clé-valeur natif | ✅ | ✅ | ✅ |
| `@capacitor/splash-screen` | Écran de démarrage | ✅ | ✅ | ✅ |
| `@capacitor/status-bar` | Barre de statut | ✅ | ✅ | ✅ |
| `@capacitor/clipboard` | Presse-papier | ✅ | ✅ | ✅ |
| `@capacitor/screen-reader` | Accessibilité (VoiceOver / TalkBack) | ✅ | ✅ | ❌ |

La colonne « Web » indique le support en tant que PWA. Certains plugins
fonctionnent dans un navigateur grâce à des alternatives JavaScript.

**Tactile.** La WebView gère nativement le toucher multipoint. Les
événements `touchstart`, `touchend`, `touchmove` sont disponibles sans
plugin. Contrairement à une souris, plusieurs doigts peuvent interagir
simultanément (pincement, rotation, glissement à deux doigts).

**Capteurs.** L'API `Sensor` du navigateur (standard W3C) donne accès à
certains capteurs sans plugin : lumière ambiante, proximité,
accélération linéaire. Le support varie selon les navigateurs et les
versions d'Android.

**Plugins communautaires.** En complément des plugins officiels, la
communauté maintient des plugins pour des fonctionnalités plus
spécifiques, accessibles sous le préfixe `@capacitor-community/*`.

| Plugin | Accès à |
|--------|---------|
| `@capacitor-community/bluetooth-le` | Bluetooth Low Energy |
| `@capacitor-community/nfc` | NFC (Android, iOS partiel) |
| `@capacitor-community/sqlite` | Base de données SQLite native |
| `@capacitor-community/health` | Apple Health, Google Fit |
| `@capacitor-community/media` | Bibliothèque musicale, vidéos |

Les indicateurs LED (voyant lumineux, flash) ne sont pas accessibles
via un plugin standard. Le flash de l'appareil photo reste la seule
source lumineuse contrôlable, via `@capacitor/camera`.

### Gestion des permissions

iOS et Android exigent une **autorisation explicite** de l'utilisateur
avant d'accéder à certaines fonctionnalités : appareil photo,
géolocalisation, notifications, contacts, microphone, etc.

Depuis Android 6.0 et iOS 10, ces autorisations sont demandées à
l'exécution (runtime permissions) et non plus à l'installation.
L'utilisateur peut :

- **Accepter** : l'accès est accordé.
- **Refuser** : l'accès est bloqué. L'application doit continuer à
  fonctionner sans plantage.
- **Révoquer** : l'utilisateur peut retirer une permission à tout
  moment depuis les réglages du téléphone.

Un plugin Capacitor expose l'état de la permission via la méthode
`checkPermissions()` et déclenche la demande avec `requestPermissions()`.

```typescript
import { Geolocation } from '@capacitor/geolocation';

const perm = await Geolocation.checkPermissions();
if (perm.location === 'denied') {
  // Afficher un message explicatif, pas une erreur
}
```

Les conséquences pour le développeur :

- **Toujours gérer le cas refusé.** Une application qui plante parce
  qu'une permission est refusée sera rejetée par les stores.
- **Ne demander qu'au moment où la fonctionnalité est nécessaire.** Pas
  au lancement de l'application.
- **Expliquer pourquoi.** Un message clair avant la demande augmente
  les chances d'acceptation.

Serene ne demande **aucune permission native** (hors lecture du
stockage local, qui est implicite et automatique). C'est une
conséquence directe du choix minimaliste : moins de fonctionnalités,
moins de demandes, moins de frictions.

## Ionic face à ses concurrents

Le développement mobile se structure autour de trois grandes approches.

### Applications natives

Développées avec Swift (iOS) ou Kotlin (Android). Performances optimales,
accès complet aux API système, mais deux codebases distinctes à
maintenir.

| Critère | Natif | Ionic |
|---------|-------|-------|
| Performance | Excellente | Très bonne |
| Code partagé | Aucun | 95 % + |
| Compétences requises | Swift/Kotlin | HTML/CSS/TS |
| Temps de développement | Long | Rapide |
| Accès aux API | Total | Via Capacitor |

### React Native

Développé par Meta (2015). Traduit des composants React en composants
natifs. [^rn]

| Critère | React Native | Ionic |
|---------|-------------|-------|
| Rendu | Composants natifs | WebView |
| Performance | Proche du natif | Très bonne |
| Framework | React | Angular/React/Vue |
| UI | Bibliothèque tierce | Composants inclus |
| Code partagé | 90 % | 95 % |

[^rn]: Le rendu natif de React Native permet des animations plus fluides
  pour des cas complexes, mais au prix d'une courbe d'apprentissage plus
  raide et d'une dépendance aux *bridges* natifs.

### Flutter

Développé par Google (2017). Utilise Dart et son propre moteur de rendu
(Impeller/Skia). [^flutter]

| Critère | Flutter | Ionic |
|---------|---------|-------|
| Langage | Dart | TypeScript |
| Rendu | Moteur propriétaire | WebView |
| UI | Widgets Material/Cupertino | Composants Ionic |
| Écosystème | Récent | Mature |
| Courbe d'apprentissage | Raide | Faible |

[^flutter]: Le moteur de rendu propriétaire de Flutter garantit une
  cohérence pixel-perfect entre plateformes, mais augmente la taille de
  l'application binaire (environ 15 Mo contre 2 Mo pour une app Ionic
  vide).

## Positionnement sur le marché

Ionic occupe une place spécifique : celle du **développeur web** qui
souhaite produire une application mobile sans bifurquer vers un
écosystème différent.

Cas d'usage typiques :

- Applications métiers internes (CRM, ERP).
- *Minimum Viable Products* (MVP) à valider rapidement.
- Applications *cross-platform* avec une équipe web existante.
- *Progressive Web Apps* (PWA) évolutives vers le mobile.
- *Prototypes* fonctionnels avant investissement natif.

Grandes entreprises utilisant Ionic : **Airbus**, **Amtrak**, **Samsung**,
**McDonald's**, **Nationwide**, **ING**. [^ref]

[^ref]: Source : section *Showcase* du site officiel d'Ionic
  (https://ionic.io/showcase) (EN).

## Compatibilité avec les frameworks

Ionic s'utilise avec plusieurs frameworks JavaScript. Chaque intégration
repose sur un paquet npm spécifique.

| Framework | Paquet npm | Statut |
|-----------|-----------|--------|
| Angular | `@ionic/angular` | Officiel, stable |
| React | `@ionic/react` | Officiel, stable |
| Vue | `@ionic/vue` | Officiel, stable |
| Aucun (vanilla) | `@ionic/core` | Possible |

La version la plus mature et la mieux documentée reste **Angular**. C'est
le framework historique d'Ionic, celui qui bénéficie du plus grand nombre
de ressources et d'exemples.

## Forces d'Ionic

- **Productivité.** Une seule codebase pour iOS, Android et Web (PWA).
- **Écosystème riche.** Composants prêts à l'emploi, documentation
  complète, communauté active.
- **Capacitor.** Accès natif fiable sans configuration complexe.
- **Design system.** Les composants Ionic respectent les *guidelines* de
  chaque plateforme (Material Design sur Android, Cupertino sur iOS).
- **Tests facilités.** Application web classique : outils de test Angular
  natifs, Chrome DevTools.
- **Déploiement progressif.** PWA d'abord, puis store mobile, sans
  réécriture.

## Limites

- **Performance brute.** Une WebView ne surpassera jamais le rendu natif
  pour des calculs lourds ou des animations complexes (jeux vidéo,
  montage vidéo).
- **Apparence.** Certains utilisateurs remarquent la différence entre une
  WebView et une interface native, surtout sur des appareils anciens.
- **Taille de l'application.** Le bundle inclut Angular, Ionic et les
  composants ; l'application de base dépasse 2 Mo.

## Conclusion

Ionic est un choix pragmatique pour les équipes maîtrisant le
développement web. Il permet d'atteindre un large public avec un effort
de développement réduit, sans sacrifier la qualité de l'expérience
utilisateur.

Dans la suite de cette formation, nous mettrons ces concepts en pratique
en construisant **Serene**, notre application de méditation.
