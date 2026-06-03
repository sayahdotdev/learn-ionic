# Premiers pas

Ce chapitre pose les fondations de **Serene** : création du projet,
structure en pages autonomes, navigation, et système de thème.

## Création du projet

Ionic met à disposition un outil en ligne de commande (CLI) pour
générer un projet fonctionnel en quelques secondes.

```shell
$ npm install -g @ionic/cli
$ ionic start serene blank --type=angular
```

La commande crée un dossier `serene/` contenant une application Ionic
minimale. Le paramètre `--type=angular` configure le projet pour
Angular. [^standalone]

[^standalone]: Le projet est configuré avec Angular en mode _standalone_
  (composants autonomes sans `NgModule`). Cette approche est la norme
  depuis Angular 14 et simplifie la structure du code.

Le dossier généré contient les éléments suivants :

```
serene/
├── src/
│   ├── app/          — Code de l'application
│   │   ├── app.config.ts
│   │   ├── app.routes.ts
│   │   ├── app.component.ts
│   │   └── pages/    — Pages de l'application
│   ├── theme/        — Fichiers de style globaux
│   ├── assets/       — Images, sons, polices
│   ├── global.scss   — Styles globaux
│   ├── index.html    — Point d'entrée HTML
│   └── main.ts       — Point d'entrée JavaScript
├── angular.json      — Configuration Angular
├── capacitor.config.ts — Configuration Capacitor
├── ionic.config.json — Configuration Ionic
└── package.json      — Dépendances et scripts
```

### Point d'entrée

Le fichier `main.ts` démarre l'application avec
`bootstrapApplication`. [^bootstrap]

```typescript
import { bootstrapApplication } from '@angular/platform-browser';
import { AppComponent } from './app/app.component';
import { appConfig } from './app/app.config';

bootstrapApplication(AppComponent, appConfig).catch((err) =>
  console.error(err),
);
```

[^bootstrap]: `bootstrapApplication` remplace `platformBrowserDynamic` +
  `AppModule`. C'est la méthode recommandée pour les projets standalone.

### Configuration

Le fichier `app.config.ts` déclare les fournisseurs (_providers_)
nécessaires à l'application.

```typescript
import { ApplicationConfig, provideZoneChangeDetection } from '@angular/core';
import { provideRouter, RouteReuseStrategy } from '@angular/router';
import { IonicRouteStrategy, provideIonicAngular } from '@ionic/angular/standalone';
import { routes } from './app.routes';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZoneChangeDetection({ eventCoalescing: true }),
    provideRouter(routes),
    { provide: RouteReuseStrategy, useClass: IonicRouteStrategy },
    provideIonicAngular(),
  ],
};
```

Quatre éléments sont configurés :

- `provideZoneChangeDetection` — optimise la détection de changements.
- `provideRouter` — active le routeur Angular.
- `RouteReuseStrategy` / `IonicRouteStrategy` — stratégie de
  réutilisation des routes propre à Ionic.
- `provideIonicAngular` — initialise le framework Ionic en mode
  standalone.

### Composant racine

Le composant `AppComponent` est le point d'entrée du rendu. Il contient
la balise `<ion-app>` qui encapsule l'ensemble de l'interface, et
`<ion-router-outlet>` qui affiche la page active.

```typescript
import { Component } from '@angular/core';
import { IonApp, IonRouterOutlet } from '@ionic/angular/standalone';

@Component({
  selector: 'app-root',
  template: '<ion-app><ion-router-outlet /></ion-app>',
  imports: [IonApp, IonRouterOutlet],
  standalone: true,
})
export class AppComponent {}
```

`imports` déclare les dépendances du composant. En mode standalone,
chaque composant importe explicitement ce dont il a besoin.

## Structure des pages

Serene fonctionne avec cinq pages. Chaque page est un composant
standalone associé à une route.

| Page | Route | Rôle |
|------|-------|------|
| Accueil | `/` | Lancement rapide, résumé du jour |
| Minuteur | `/timer` | Session de méditation chronométrée |
| Historique | `/history` | Liste des sessions passées |
| Statistiques | `/stats` | Chiffres et tendances |
| Réglages | `/settings` | Préférences de l'utilisateur |

Chaque page suit la même organisation :

```
pages/home/
├── home.page.ts      — Composant de la page
└── home.routes.ts    — Configuration de la route
```

### Définition des routes

Le fichier `app.routes.ts` centralise la configuration du routeur.

```typescript
import { Routes } from '@angular/router';

export const routes: Routes = [
  {
    path: '',
    loadChildren: () => import('./pages/home/home.routes').then((m) => m.routes),
  },
  {
    path: 'timer',
    loadChildren: () =>
      import('./pages/timer/timer.routes').then((m) => m.routes),
  },
  {
    path: 'history',
    loadChildren: () =>
      import('./pages/history/history.routes').then((m) => m.routes),
  },
  {
    path: 'stats',
    loadChildren: () =>
      import('./pages/stats/stats.routes').then((m) => m.routes),
  },
  {
    path: 'settings',
    loadChildren: () =>
      import('./pages/settings/settings.routes').then((m) => m.routes),
  },
];
```

Chaque page est chargée à la demande (_lazy loading_) via
`loadChildren`. Le navigateur ne télécharge le code d'une page que
lorsque l'utilisateur la visite pour la première fois.

### Page type

Une page est un composant Angular standard. Elle importe les composants
Ionic dont elle a besoin.

```typescript
import { Component } from '@angular/core';
import { IonContent, IonHeader, IonToolbar, IonTitle } from '@ionic/angular/standalone';

@Component({
  selector: 'app-home',
  template: `
    <ion-header>
      <ion-toolbar>
        <ion-title>Serene</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content class="ion-padding">
      <p>Accueil</p>
    </ion-content>
  `,
  imports: [IonContent, IonHeader, IonToolbar, IonTitle],
  standalone: true,
})
export class HomePage {}
```

Les composants Ionic sont importés depuis
`@ionic/angular/standalone`. [^directives] Le template utilise des
balises natives Ionic : `<ion-header>`, `<ion-toolbar>`,
`<ion-content>`.

[^directives]: Dans le mode standalone, les composants Ionic sont
  importés un par un. Cela garantit que seuls les composants réellement
  utilisés sont inclus dans le bundle final (_tree-shaking_).

La configuration de la route est minimale :

```typescript
import { Routes } from '@angular/router';
import { HomePage } from './home.page';

export const routes: Routes = [
  { path: '', component: HomePage },
];
```

## Système de thème

Serene utilise un système de thème inspiré du design system
**tetragonisme** : minimaliste, monochrome, typographique.

### Polices

Trois familles de caractères sont chargées depuis Google Fonts :

| Police | Usage | Poids |
|--------|-------|-------|
| Inter | Texte courant | Regular 400, Medium 500, SemiBold 600, Bold 700 |
| Playfair Display | Titres | Regular 400, Bold 700 |
| JetBrains Mono | Code, données | Regular 400, Medium 500, Bold 700 |

L'import se fait dans `index.html` :

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&family=Playfair+Display:wght@400;700&display=swap" rel="stylesheet" />
```

Les familles sont déclarées comme variables CSS dans
`src/theme/variables.scss`.

```scss
:root {
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Helvetica Neue', Arial, sans-serif;
  --font-serif: 'Playfair Display', Georgia, 'Times New Roman', serif;
  --font-mono: 'JetBrains Mono', 'SF Mono', 'Fira Code', monospace;
}
```

### Couleurs

Serene suit une palette monochrome. Aucune couleur décorative n'est
utilisée. [^couleur]

[^couleur]: La seule exception est le bleu de focus (`#8AB4FF`) pour
  l'accessibilité au clavier. Il n'apparaît qu'au moment de la
  navigation.

#### Mode clair

| Rôle | Couleur | Hex |
|------|---------|-----|
| Fond de page | Blanc cassé | `#F6F6F6` |
| Surface (carte, barre) | Blanc | `#FFFFFF` |
| Texte principal | Noir profond | `#111111` |
| Texte secondaire | Gris | `#444444` |
| Texte atténué | Gris moyen | `#777777` |
| Bordure | Gris clair | `#E1E1E1` |

#### Mode sombre

| Rôle | Couleur | Hex |
|------|---------|-----|
| Fond de page | Noir profond | `#111111` |
| Surface | Gris très foncé | `#222222` |
| Texte principal | Blanc cassé | `#F6F6F6` |
| Texte secondaire | Gris clair | `#BBBBBB` |
| Bordure | Gris foncé | `#333333` |

### Espacement

Les espacements suivent une échelle modulaire basée sur 4 pixels.

```scss
--space-1: 4px;
--space-2: 8px;
--space-3: 12px;
--space-4: 16px;
--space-5: 20px;
--space-6: 24px;
--space-7: 28px;
--space-8: 30px;
--space-9: 40px;
--space-10: 48px;
--space-12: 60px;
--space-14: 80px;
```

### Animation

La courbe d'accélération est unique : `cubic-bezier(0.2, 0, 0.4, 1)`.
Elle produit un mouvement sobre, sans rebond, sans emphase.

| Durée | Usage |
|-------|-------|
| 150 ms | Interactions rapides (hover, focus) |
| 200 ms | Transitions standard |
| 400 ms | Entrées en scène |

### Activation du mode sombre

Le mode sombre s'active en ajoutant la classe `.dark` à l'élément
`<html>` ou `<body>`. Ionic fournit la palette
`dark.class.css` prête à l'emploi.

```scss
// global.scss
@import "@ionic/angular/css/palettes/dark.class.css";
```

L'utilisateur pourra basculer entre les deux modes depuis la page
Réglages, que nous construirons dans un prochain chapitre.

## Lancement de l'application

Pour tester l'application dans un navigateur :

```shell
$ ionic serve
```

Cette commande compile le projet, lance un serveur de développement, et
ouvre une fenêtre dans le navigateur par défaut. Toute modification du
code source déclenche une recompilation automatique.

## Exercice

1. Explorez la structure du projet créé par `ionic start`. Identifiez le
   rôle de chaque fichier.
2. Remplacez le titre de l'application « Blank » par « Serene » dans la
   page d'accueil.
3. Ajoutez une sixième page « À propos » avec une route `/about`.
