# Introduction

Ce chapitre introductif pose le cadre de la formation, les prérequis
techniques, les objectifs pédagogiques et le déroulé général.

## Objectifs de la formation

À l'issue de cette formation, vous serez capable de :

- Créer une application hybride avec Ionic et Angular.
- Structurer une application en pages, composants et services.
- Utiliser les composants natifs de l'appareil (son, stockage).
- Persister des données localement.
- Produire une interface respectueuse des principes du design
  minimaliste.
- Packager et déployer l'application sur les plateformes mobiles.

## Application support

L'application développée pendant la formation s'appelle **Serene**. C'est
un minuteur de méditation minimaliste. Elle permet de lancer des sessions
chronométrées, d'écouter des ambiances sonores, de consulter son
historique et de suivre ses statistiques.

## Philosophie du projet

Serene est pensée comme une application **minimaliste**. Ce terme
désigne à la fois une approche de design et une position sur le marché.

**Digital minimalism.** [^minimalisme] Cette philosophie consiste à
réduire volontairement les fonctionnalités d'un logiciel pour ne
conserver que celles qui servent réellement l'utilisateur. À l'opposé
des applications « usine à gaz » qui accumulent des options, une app
minimaliste assume de faire peu de choses, mais de les faire bien.

[^minimalisme]: Le terme a été popularisé par Cal Newport dans son
  ouvrage _Digital Minimalism : Choosing a Focused Life in a Noisy
  World_ (2019). (EN)

**Coût cognitif.** Chaque option, chaque bouton, chaque paramètre
supplémentaire augmente la charge mentale de l'utilisateur. Une
interface dépouillée réduit ce coût et permet à l'utilisateur de se
concentrer sur l'essentiel — ici, la méditation.

Les avantages concrets pour Serene :

- **Pas de courbe d'apprentissage.** L'écran d'accueil propose une
  action principale : commencer.
- **Moins d'autorisations.** Une app minimaliste ne demande l'accès
  qu'aux ressources dont elle a vraiment besoin. Serene n'utilise ni
  GPS, ni caméra, ni contacts. Son unique dépendance native est le
  stockage local, qui ne nécessite aucune boîte de dialogue de
  permission.
- **Concurrence par la qualité d'usage.** Face à des applications
  établies comme Headspace ou Calm, Serene ne cherche pas à rivaliser
  par le nombre de fonctionnalités, mais par la clarté, la rapidité et
  le respect de l'attention de l'utilisateur.

Cette approche a un nom : le **digital minimalism**. [^minimalisme]
C'est une école de pensée qui influence le design produit, l'ingénierie
logicielle et même le modèle économique de certaines applications.

## Prérequis

Avant de commencer, assurez-vous de disposer des éléments suivants :

- **Node.js** (version 22 ou supérieure).
  [Télécharger Node.js](https://nodejs.org/)
- **NPM** (version 10 ou supérieure, inclus avec Node.js).
- **Ionic CLI** : `npm install -g @ionic/cli`.
- **Angular CLI** : `npm install -g @angular/cli`.
- Un éditeur de code (Visual Studio Code, WebStorm, etc.).
- Un navigateur moderne (Chrome, Firefox, Edge).

Des connaissances de base en Angular et en TypeScript sont requises. Si
ce n'est pas le cas, reportez-vous à la [documentation
officielle d'Angular](https://angular.io/docs) (EN) avant d'entamer cette
formation.

## Déroulé

La formation est organisée en huit chapitres :

0. **Introduction** — Prérequis, objectifs, déroulé. (ce chapitre)
1. **Histoire et contexte** — Ionic dans le paysage du développement
   mobile, comparaison avec les alternatives.
2. **Premiers pas** — Création du projet, navigation, thème visuel.
3. **Timer de méditation** — Développement du composant central,
   gestion du temps et des états.
4. **Ambiances sonores** — Lecteur audio intégré, sélection de sons.
5. **Persistance des données** — Sauvegarde des sessions avec
   Ionic Storage.
6. **Statistiques** — Agrégation des données, visualisation.
7. **Aller plus loin** — Packaging, déploiement, ressources et veille
   technologique.

Chaque chapitre alterne apports théoriques et mise en pratique. Les
exercices sont conçus pour être réalisés sur machine, en suivant le fil
du code.

## Conventions d'écriture

- Les blocs de code sont présentés en `monospace`.
- Les instructions à exécuter dans le terminal commencent par `$` .
- Les fichiers et dossiers sont mentionnés entre guillemets.
- Les notes de bas de page apportent des précisions contextuelles.
- Les termes en langue anglaise sont suivis de la mention (EN).

## Conventions de code

- L'application utilise la dernière version stable d'Angular en mode
  `standalone`. [^standalone]
- Les composants sont organisés par fonctionnalité.
- Les services injectables centralisent la logique métier.
- Les variables CSS globales suivent une échelle de design cohérente.

[^standalone]: Depuis Angular 14, les composants peuvent être déclarés
  sans `NgModule`. Cette approche simplifie l'architecture et réduit le
  boilerplate.

## Licence

Le cours et l'application sont publiés sous licence
[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/).
Vous pouvez les utiliser, les modifier et les partager dans un cadre non
commercial, à condition de citer l'auteur.

Auteur : **Sayah EL YATIM** — [@sayahdotdev](https://github.com/sayahdotdev)
