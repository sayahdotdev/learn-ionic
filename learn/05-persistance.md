# Persistance des données

Les sessions de méditation doivent être conservées entre deux
utilisations. Ce chapitre met en place le stockage local des données
avec `localStorage`.

## Architecture

Le système de persistance repose sur trois couches :

```
StorageService      — Accès bas niveau à localStorage
SessionService      — CRUD des sessions de méditation
SettingsService     — Préférences utilisateur
```

```
src/app/
├── models/
│   └── session.model.ts      — Interfaces Session et Settings
└── services/
    ├── storage.service.ts     — Wrapper localStorage
    └── session.service.ts     — SessionService + SettingsService
```

## Modèles de données

Deux interfaces définissent la structure des données persistées.

```typescript
export interface Session {
  id: string;
  startTime: string;       // ISO 8601
  endTime: string;         // ISO 8601
  duration: number;        // en secondes
  completed: boolean;
  sound: string;           // nom de l'ambiance utilisée
}

export interface Settings {
  defaultDuration: number; // minutes
  defaultSound: string;
  intervalMinutes: number; // intervalle des cloches
  theme: 'light' | 'dark';
}
```

Chaque session correspond à une utilisation complète du minuteur.

## StorageService

Le `StorageService` est un wrapper asynchrone autour de `localStorage`.
[^localstorage]

```typescript
@Injectable({ providedIn: 'root' })
export class StorageService {
  async get<T>(key: string): Promise<T | null> {
    const val = localStorage.getItem(key);
    return val ? JSON.parse(val) : null;
  }

  async set(key: string, value: unknown): Promise<void> {
    localStorage.setItem(key, JSON.stringify(value));
  }

  async remove(key: string): Promise<void> {
    localStorage.removeItem(key);
  }
}
```

[^localstorage]: `localStorage` est un stockage clé-valeur synchrone
  propre au navigateur. Les données sont conservées après la fermeture
  de l'application et ne sont pas effacées par le nettoyage du cache.
  Sa limite est d'environ 5 Mo, largement suffisante pour des sessions
  de méditation.

Les méthodes sont asynchrones par anticipation : si le stockage passe
un jour sur une solution native (comme `@capacitor/preferences`),
l'interface restera identique.

## SessionService

`SessionService` maintient en mémoire la liste des sessions et la
synchronise avec le stockage à chaque modification.

```typescript
@Injectable({ providedIn: 'root' })
export class SessionService {
  private readonly sessions$ = new BehaviorSubject<Session[]>([]);
  readonly sessions: Observable<Session[]> = this.sessions$.asObservable();

  async load(): Promise<void> {
    const data = await this.storage.get<Session[]>(SESSIONS_KEY);
    this.sessions$.next(data ?? []);
  }

  async add(session: Omit<Session, 'id'>): Promise<Session> {
    const s: Session = { ...session, id: crypto.randomUUID() };
    const updated = [...this.sessions$.value, s];
    this.sessions$.next(updated);
    await this.storage.set(SESSIONS_KEY, updated);
    return s;
  }
}
```

`BehaviorSubject` est un type d'observable qui conserve la dernière
valeur émise. Tout composant abonné reçoit immédiatement la valeur
courante, puis les mises à jour suivantes.

### Chargement au démarrage

Le service est initialisé dans le composant racine `AppComponent` pour
que les données soient disponibles avant l'affichage de la première
page.

```typescript
export class AppComponent implements OnInit {
  constructor(
    private sessionService: SessionService,
    private settingsService: SettingsService,
  ) {}

  async ngOnInit(): Promise<void> {
    await this.sessionService.load();
    await this.settingsService.load();
  }
}
```

### Sauvegarde d'une session

La sauvegarde est déclenchée dans la page Timer lorsque le minuteur
atteint l'état `completed`.

```typescript
if (s.state === 'completed') {
  const now = new Date();
  await this.sessionService.add({
    startTime: new Date(now.getTime() - s.totalSeconds * 1000).toISOString(),
    endTime: now.toISOString(),
    duration: s.totalSeconds,
    completed: true,
    sound: this.audioService.currentSound,
  });
}
```

L'heure de début est calculée en soustrayant la durée totale à l'heure
actuelle. [^iso]

[^iso]: Le format ISO 8601 (`2026-06-02T14:30:00.000Z`) est le format
  standard d'échange de dates. Il est triable, lisible et reconnu par
  `new Date()`.

## SettingsService

`SettingsService` suit le même modèle que `SessionService` mais pour
les préférences utilisateur. Les valeurs par défaut sont définies dans
une constante.

```typescript
const DEFAULT_SETTINGS: Settings = {
  defaultDuration: 10,
  defaultSound: 'silence',
  intervalMinutes: 0,
  theme: 'dark',
};
```

Le service expose une méthode `update` pour modifier des préférences
individuellement.

```typescript
async update(partial: Partial<Settings>): Promise<Settings> {
  const updated = { ...this.settings$.value, ...partial };
  this.settings$.next(updated);
  await this.storage.set(SETTINGS_KEY, updated);
  return updated;
}
```

## Initialisation de l'application

Le fichier `main.ts` charge l'application, qui initialise à son tour
les services de persistance.

```typescript
bootstrapApplication(AppComponent, appConfig);
```

L'ordre est le suivant :

1. Angular crée les services (tous marqués `providedIn: 'root'`).
2. Angular crée le composant `AppComponent`.
3. `ngOnInit` charge les données depuis le stockage local.
4. Le routeur affiche la page demandée.
5. Les pages peuvent lire `sessions$` ou `settings$` qui contiennent
   déjà les données.

Ce mécanisme garantit que les données sont toujours disponibles au
moment du rendu.

## Exercice

1. Ajoutez une méthode `delete(id)` à `SessionService` pour permettre
   la suppression d'une session depuis l'historique.
2. Modifiez `TimerService.start()` pour lire la durée par défaut depuis
   `SettingsService` plutôt que de la fixer à 10 minutes.
3. Ajoutez un compteur de sessions totales dans `SessionService` et
   exposez-le via un observable.
