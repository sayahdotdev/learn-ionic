# Timer de méditation

Le timer est le cœur de Serene. Ce chapitre construit le service de
chronomètre et l'interface visuelle qui l'accompagne.

## Architecture

Le timer est réparti en deux fichiers :

```
src/app/
├── services/
│   └── timer.service.ts       — Logique du chronomètre
└── components/
    └── timer-circle/
        └── timer-circle.component.ts  — Affichage circulaire
```

Le service contient toute la logique métier. Le composant d'affichage
ne fait que rendre les données qu'il reçoit.

## Service TimerService

Le service est créé avec `@Injectable({ providedIn: 'root' })`. Cela
signifie qu'une seule instance est partagée dans toute l'application.
[^providedIn]

[^providedIn]: Le décorateur `providedIn: 'root'` enregistre le service
  auprès de l'injecteur racine d'Angular. Il n'est pas nécessaire de
  l'ajouter aux `providers` d'un module.

### États du timer

Le chronomètre peut se trouver dans quatre états :

```
idle → running → paused → running
                ↘ completed
```

Chaque état détermine les actions possibles et l'affichage.

```typescript
export type TimerState = 'idle' | 'running' | 'paused' | 'completed';
```

### Gestion du temps avec RxJS

Le service utilise `interval()` de RxJS pour décrémenter le compteur
chaque seconde. [^rxjs]

[^rxjs]: RxJS (Reactive Extensions for JavaScript) est une bibliothèque
  de programmation réactive incluse dans Angular. Elle permet de
  manipuler des flux de données asynchrones avec des opérateurs
  puissants.

```typescript
start(): void {
  const total = this.duration$.value * 60;
  if (this.state === 'idle') {
    this.remaining$.next(total);
  }
  this.state$.next('running');
  this.startTicking();
}

private startTicking(): void {
  this.tickSubscription = interval(1000)
    .pipe(
      takeWhile(() => this.remaining$.value > 0),
    )
    .subscribe(() => {
      const next = this.remaining$.value - 1;
      if (next <= 0) {
        this.remaining$.next(0);
        this.state$.next('completed');
        this.stopTicking();
      } else {
        this.remaining$.next(next);
      }
    });
}
```

`interval(1000)` émet une valeur toutes les 1000 millisecondes.
L'opérateur `takeWhile` arrête le flux automatiquement quand le compteur
atteint zéro.

### Comportements exposés

| Méthode | Description |
|---------|-------------|
| `setDuration(minutes)` | Modifie la durée (uniquement à l'arrêt) |
| `start()` | Démarre le chronomètre |
| `pause()` | Met en pause |
| `resume()` | Reprend après pause |
| `stop()` | Arrête et réinitialise |

### Observable de statut

La méthode `status$` combine les informations de temps et d'état en un
seul flux. Le composant n'a qu'à s'y abonner.

```typescript
readonly status$: Observable<TimerStatus> = this.remaining$.pipe(
  map(() => this.getStatus()),
);

private getStatus(): TimerStatus {
  const total = this.duration$.value * 60;
  const remaining = Math.max(0, this.remaining$.value);
  return {
    remainingSeconds: remaining,
    totalSeconds: total,
    progress: total > 0 ? remaining / total : 0,
    state: this.state$.value,
    minutes: Math.floor(remaining / 60),
    seconds: remaining % 60,
  };
}
```

L'interface `TimerStatus` regroupe toutes les données nécessaires au
rendu :

```typescript
export interface TimerStatus {
  remainingSeconds: number;
  totalSeconds: number;
  progress: number;
  state: TimerState;
  minutes: number;
  seconds: number;
}
```

## Cercle de progression

Le composant `TimerCircleComponent` affiche le temps restant sous forme
d'un cercle animé.

```typescript
@Component({
  selector: 'app-timer-circle',
  template: `
    <svg viewBox="0 0 200 200">
      <circle cx="100" cy="100" r="90" class="track" />
      <circle
        cx="100" cy="100" r="90"
        class="progress"
        [ngStyle]="{
          strokeDashoffset: 565.48 * (1 - (status.progress || 1))
        }"
      />
      <text x="100" y="90" class="value" text-anchor="middle">
        {{ pad(status.minutes) }}:{{ pad(status.seconds) }}
      </text>
      <text x="100" y="115" class="hint" text-anchor="middle">
        {{ hint }}
      </text>
    </svg>
  `,
  standalone: true,
})
```

Le cercle utilise une technique SVG : `stroke-dasharray` définit la
longueur du trait (565,48 = 2π × 90), `stroke-dashoffset` le décalage.
En modifiant le décalage, on obtient l'effet de progression circulaire.

```
Circonférence = 2 × π × r = 2 × π × 90 ≈ 565,48
```

### Affichage du temps

La fonction `pad()` ajoute un zéro devant les unités pour obtenir un
affichage cohérent :

```typescript
pad(n: number): string {
  return n.toString().padStart(2, '0');
}
```

`padStart` est une méthode native de JavaScript (ES2017). Elle garantit
que les nombres sont formatés sur deux chiffres (00, 01, ..., 59).

## Page Timer

La page Timer orchestre le service et le composant d'affichage. Elle
s'abonne à `status$` dans le constructeur et met à jour une propriété
locale à chaque changement.

```typescript
export class TimerPage implements OnDestroy {
  status: TimerStatus = { /* valeurs initiales */ };
  hint = 'Prêt à méditer';

  constructor(readonly timerService: TimerService) {
    this.sub = timerService.status$.subscribe((s) => {
      this.status = s;
      this.hint = s.state === 'running'
        ? 'En cours'
        : s.state === 'completed'
          ? 'Session terminée'
          : 'Prêt à méditer';
    });
  }

  start(): void { this.timerService.start(); }
  pause(): void { this.timerService.pause(); }
  // ...
}
```

### Contrôles contextuels

L'interface affiche des boutons différents selon l'état du timer.

```html
@if (status.state === 'idle') {
  <ion-button (click)="start()" shape="round" size="large">
    <ion-icon slot="icon-only" name="play" />
  </ion-button>
}
@if (status.state === 'running') {
  <ion-button (click)="pause()" shape="round" size="large" fill="outline">
    <ion-icon slot="icon-only" name="pause" />
  </ion-button>
}
@if (status.state === 'paused') {
  <ion-button (click)="resume()" shape="round" size="large">
    <ion-icon slot="icon-only" name="play" />
  </ion-button>
  <ion-button (click)="stop()" shape="round" size="large" fill="outline">
    <ion-icon slot="icon-only" name="stop" />
  </ion-button>
}
@if (status.state === 'completed') {
  <ion-button (click)="close()" shape="round" size="large">
    Terminer
  </ion-button>
}
```

Les icônes proviennent de la bibliothèque **Ionicons**. [^ionicons]
Elles sont enregistrées avec `addIcons`.

[^ionicons]: Ionicons est la bibliothèque d'icônes officielle d'Ionic.
  Elle contient plus de 1 300 icônes vectorielles.
  https://ionicons.com/ (EN)

### Sélecteur de durée

Quand le timer est à l'arrêt, la page affiche un sélecteur de durée.

```html
<ion-list>
  <ion-list-header>Durée</ion-list-header>
  <ion-item>
    <ion-label>Minutes</ion-label>
    <ion-select
      [value]="timerService.duration"
      (ionChange)="changeDuration($event.detail.value)"
      interface="popover"
    >
      <ion-select-option [value]="5">5</ion-select-option>
      <ion-select-option [value]="10">10</ion-select-option>
      <!-- ... -->
      <ion-select-option [value]="60">60</ion-select-option>
    </ion-select>
  </ion-item>
</ion-list>
```

## Exercice

1. Ajoutez un bouton `+1 min` et `-1 min` qui ajustent la durée à la
   volée pendant la session (si l'état est `running` ou `paused`).
2. Jouez un son court avec `AudioContext` lorsque le timer atteint
   zéro.
3. Affichez l'heure de fin estimée en dessous du cercle de progression.
