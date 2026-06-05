# Statistiques et suivi

Ce chapitre construit les pages d'historique et de statistiques, qui
permettent à l'utilisateur de visualiser sa pratique dans le temps.

## Page d'accueil

La page d'accueil affiche un résumé immédiat : nombre de sessions,
streak actuel, temps total. Elle sert de tableau de bord.

```typescript
export class HomePage implements OnInit {
  totalSessions = 0;
  streak = 0;
  totalHours = 0;

  ngOnInit(): void {
    this.sessionService.sessions.subscribe((sessions) => {
      const completed = sessions.filter((s) => s.completed);
      this.totalSessions = completed.length;
      this.streak = this.calcStreak(completed);
      const totalSec = completed.reduce((sum, s) => sum + s.duration, 0);
      this.totalHours = Math.floor(totalSec / 3600);
    });
  }
}
```

### Calcul du streak

Le streak (_série_ en français) est le nombre de jours consécutifs
pendant lesquels l'utilisateur a réalisé au moins une session.

```typescript
private calcStreak(sessions: Session[]): number {
  if (sessions.length === 0) return 0;
  const days = new Set(sessions.map((s) => s.startTime.slice(0, 10)));
  let count = 0;
  const today = new Date();
  for (let i = 0; i < 365; i++) {
    const d = new Date(today);
    d.setDate(d.getDate() - i);
    if (days.has(d.toISOString().slice(0, 10))) count++;
    else if (i > 0) break;
  }
  return count;
}
```

L'algorithme remonte le temps jour par jour. Il s'arrête au premier
jour sans session. [^set]

[^set]: `Set` est une structure de données JavaScript qui ne contient
  que des valeurs uniques. Tester l'appartenance avec `has()` est
  instantané (complexité O(1)).

### Navigation

Des boutons de navigation secondaires dirigent vers les autres pages.

```html
<ion-button routerLink="/timer" expand="block" size="large" shape="round">
  <ion-icon slot="start" name="timer-outline" />
  Commencer
</ion-button>

<ion-button routerLink="/history" fill="outline" shape="round">
  <ion-icon slot="start" name="time-outline" />
  Historique
</ion-button>
<ion-button routerLink="/stats" fill="outline" shape="round">
  <ion-icon slot="start" name="stats-chart-outline" />
  Statistiques
</ion-button>
```

`routerLink` est une directive d'Angular qui permet la navigation sans
rechargement de la page.

## Page d'historique

La page d'historique liste toutes les sessions passées, de la plus
récente à la plus ancienne.

```html
<ion-list>
  @for (s of sessions; track s.id) {
    <ion-item>
      <ion-label>
        <h2>{{ s.startTime | date:'EEEE d MMMM yyyy' }}</h2>
        <p>{{ formatDuration(s.duration) }} · {{ soundLabel(s.sound) }}</p>
      </ion-label>
      <ion-icon slot="end" [name]="s.completed ? 'checkmark' : 'close'" />
    </ion-item>
  }
</ion-list>
```

### Pipe Date

Angular fournit un pipe `date` intégré pour formater les dates. [^pipe]

```typescript
s.startTime | date:'EEEE d MMMM yyyy'
```

| Paramètre | Résultat |
|-----------|----------|
| `'EEEE'` | Nom complet du jour (lundi, mardi...) |
| `'d'` | Numéro du jour |
| `'MMMM'` | Nom complet du mois |
| `'yyyy'` | Année sur 4 chiffres |

[^pipe: Les pipes Angular transforment des données dans le template sans
  modifier la valeur sous-jacente. Ils sont idéaux pour le formatage.

### Formatage de la durée

Le formatage de la durée est fait par une méthode simple :

```typescript
formatDuration(seconds: number): string {
  const m = Math.floor(seconds / 60);
  const s = seconds % 60;
  if (m === 0) return `${s} s`;
  if (s === 0) return `${m} min`;
  return `${m} min ${s} s`;
}
```

### État vide

Quand aucune session n'existe, un message guide l'utilisateur.

```html
@if (sessions.length === 0) {
  <div class="empty-state">
    <p>Aucune session pour le moment.</p>
    <p>Lancez un minuteur pour commencer.</p>
  </div>
}
```

## Page de statistiques

La page de statistiques affiche des données agrégées et une
visualisation simple.

### Cartes de statistiques

Les trois indicateurs principaux sont présentés dans une grille.

```html
<div class="stat-grid">
  <div class="stat-card">
    <span class="stat-value">{{ totalTimeFormatted }}</span>
    <span class="stat-label">Temps total</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">{{ totalSessions }}</span>
    <span class="stat-label">Sessions</span>
  </div>
  <div class="stat-card">
    <span class="stat-value">{{ streak }}</span>
    <span class="stat-label">Streak (jours)</span>
  </div>
</div>
```

### Graphique en barres SVG

La répartition des 7 derniers jours est affichée sous forme d'un
graphique en barres horizontales, généré en SVG.

```html
<svg viewBox="0 0 280 120" class="chart">
  @for (d of dailyStats; track d.date; let i = $index) {
    <rect
      [attr.x]="i * 40"
      [attr.y]="100 - barHeight(d.minutes)"
      [attr.width]="30"
      [attr.height]="barHeight(d.minutes)"
      [class.has-data]="d.minutes > 0"
    />
    <text
      [attr.x]="i * 40 + 15"
      y="116"
      text-anchor="middle"
      class="chart-label"
    >{{ d.label }}</text>
  }
</svg>
```

SVG (Scalable Vector Graphics) est un format vectoriel natif du
navigateur. [^svg] Les attributs `x`, `y`, `width`, `height` sont
calculés dynamiquement.

[^svg]: SVG est supporté par tous les navigateurs modernes. Il permet
  de créer des graphiques sans bibliothèque externe, en pure HTML.

La hauteur de chaque barre est calculée proportionnellement à la valeur
maximale de la période.

```typescript
barHeight(minutes: number): number {
  return Math.max(0, (minutes / this.maxDailyMinutes) * 90);
}
```

### Agrégation quotidienne

Les sessions sont regroupées par jour avec `Array.filter`.

```typescript
private last7Days(sessions: Session[]): DailyStat[] {
  const result: DailyStat[] = [];
  const today = new Date();
  for (let i = 6; i >= 0; i--) {
    const d = new Date(today);
    d.setDate(d.getDate() - i);
    const key = d.toISOString().slice(0, 10);
    const daySessions = sessions.filter((s) =>
      s.startTime.startsWith(key),
    );
    const totalMin = Math.round(
      daySessions.reduce((sum, s) => sum + s.duration, 0) / 60,
    );
    result.push({
      date: key,
      label: ['Dim', 'Lun', 'Mar', 'Mer', 'Jeu', 'Ven', 'Sam'][d.getDay()],
      minutes: totalMin,
      sessions: daySessions.length,
    });
  }
  return result;
}
```

`startsWith(key)` est une méthode de chaîne de caractères. En
comparant le début de la date ISO (10 premiers caractères :
`2026-06-02`), on identifie les sessions d'un jour donné sans avoir à
créer d'objets `Date`.

## Exercice

1. Ajoutez un filtre par mois sur la page d'historique (sélecteur
   `ion-select` avec les 12 derniers mois).
2. Ajoutez le calcul de la « moyenne quotidienne » sur la page de
   statistiques.
3. Utilisez `ion-segment` pour basculer entre la vue « 7 jours » et
   « 30 jours » sur le graphique.
