# Ambiances sonores

Le son joue un rôle important dans l'expérience de méditation. Ce
chapitre ajoute à Serene la possibilité de jouer des ambiances sonores
pendant les sessions et une sonnerie à la fin.

## API Audio du navigateur

Le Web Audio API permet de générer et de manipuler du son directement
dans le navigateur, sans fichier audio externe. [^webaudio]

[^webaudio]: Web Audio API est une spécification W3C supportée par tous
  les navigateurs modernes.
  https://developer.mozilla.org/fr/docs/Web/API/Web_Audio_API (EN)

Le point d'entrée est `AudioContext` :

```typescript
const ctx = new AudioContext();
```

Un `AudioContext` est un graphe de nœuds audio connectés entre eux :

```
OscillatorNode → GainNode → AudioContext.destination
```

Chaque nœud modifie le signal d'une façon spécifique.

| Nœud | Rôle |
|------|------|
| `OscillatorNode` | Génère une onde sonore (sine, square, sawtooth, triangle) |
| `AudioBufferSourceNode` | Joue un tampon audio pré-rempli |
| `GainNode` | Contrôle le volume |
| `BiquadFilterNode` | Filtre les fréquences (passe-bas, passe-haut) |

## Service Audio

Le service `AudioService` encapsule le Web Audio API et expose une
interface simple.

```typescript
@Injectable({ providedIn: 'root' })
export class AudioService {
  private readonly ctx = new AudioContext();
  private readonly gainNode: GainNode;
  // ...
}
```

Trois opérations sont exposées :

```typescript
playBell(): void       // Sonnerie de fin de session
play(sound): void      // Lance une ambiance sonore
stop(): void           // Arrête l'ambiance
setVolume(v): void     // Ajuste le volume
```

### Sonnerie de fin

La sonnerie est un oscillateur sinusoïdal pur à 880 Hz (La5) avec une
enveloppe d'extinction progressive.

```typescript
playBell(): void {
  const osc = this.ctx.createOscillator();
  const env = this.ctx.createGain();
  osc.frequency.value = 880;
  osc.type = 'sine';
  env.gain.setValueAtTime(0.3, this.ctx.currentTime);
  env.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + 2);
  osc.connect(env);
  env.connect(this.ctx.destination);
  osc.start();
  osc.stop(this.ctx.currentTime + 2);
}
```

`setValueAtTime` et `exponentialRampToValueAtTime` créent une courbe de
volume qui décroît exponentiellement, produisant un effet de résonance.

### Ambiances générées procéduralement

Cinq ambiances sont disponibles. Aucune ne nécessite de fichier audio
externe.

| Ambiance | Technique |
|----------|-----------|
| Silence | Aucun son |
| Bruit brun | Bruit aléatoire filtré par intégration |
| Bruit blanc | Bruit aléatoire uniforme |
| Pluie | Bruit blanc filtré par moyenne mobile |
| Océan | Bruit brun modulé par un oscillateur basse fréquence |

Le principe est le même pour chaque ambiance : remplir un tampon audio
(`AudioBuffer`) avec des échantillons calculés, puis le lire en boucle.

```typescript
play(sound: AmbientSound): void {
  this.stop();
  if (sound === 'silence') return;

  this.source = this.ctx.createBufferSource();
  const buffer = this.ctx.createBuffer(1, bufSize, this.ctx.sampleRate);
  const data = buffer.getChannelData(0);

  switch (sound) {
    case 'brown-noise': this.fillBrownNoise(data); break;
    case 'white-noise': this.fillWhiteNoise(data); break;
    // ...
  }

  this.source.buffer = buffer;
  this.source.loop = true;
  this.source.connect(this.gainNode);
  this.source.start();
}
```

#### Bruit blanc

Le bruit blanc est la forme la plus simple : chaque échantillon est une
valeur aléatoire entre -1 et 1.

```typescript
private fillWhiteNoise(data: Float32Array): void {
  for (let i = 0; i < data.length; i++) {
    data[i] = Math.random() * 2 - 1;
  }
}
```

#### Bruit brun

Le bruit brun (ou bruit de Brown) ajoute une corrélation entre les
échantillons successifs. Le résultat est plus grave et plus doux que le
bruit blanc.

```typescript
private fillBrownNoise(data: Float32Array): void {
  let val = 0;
  for (let i = 0; i < data.length; i++) {
    val += (Math.random() * 2 - 1) * 0.02;
    val = Math.max(-1, Math.min(1, val));
    data[i] = val * 0.3;
  }
}
```

#### Pluie

La pluie est un bruit blanc filtré par une moyenne mobile, ce qui lisse
les hautes fréquences et produit un bruit plus « doux ».

```typescript
private fillRain(data: Float32Array): void {
  for (let i = 0; i < data.length; i++) {
    data[i] = Math.random() * 2 - 1;
  }
  for (let i = 1; i < data.length; i++) {
    data[i] = (data[i] + data[i - 1]) * 0.5;
  }
}
```

#### Océan

L'océan est un bruit brun dont le volume est modulé par un oscillateur
basse fréquence (LFO, _Low Frequency Oscillator_) à 0,1 Hz. Cela produit
un effet de vagues régulières.

```typescript
if (sound === 'ocean') {
  this.lfo = this.ctx.createOscillator();
  this.lfoGain = this.ctx.createGain();
  this.lfo.frequency.value = 0.1;
  this.lfoGain.gain.value = 0.3;
  this.lfo.connect(this.lfoGain);
  this.lfoGain.connect(this.gainNode.gain);
  this.lfo.start();
}
```

## Composant SoundPicker

Le sélecteur de sons est un composant autonome qui affiche les
ambiances disponibles sous forme de « chips » cliquables.

```typescript
@Component({
  selector: 'app-sound-picker',
  template: `
    <div class="sound-grid">
      @for (s of sounds; track s.id) {
        <button
          class="sound-chip"
          [class.active]="s.id === active"
          (click)="select.emit(s.id)"
        >
          <ion-icon [name]="iconFor(s.id)" />
          <span>{{ s.label }}</span>
        </button>
      }
    </div>
  `,
  standalone: true,
})
```

Le composant reçoit l'ambiance active en entrée et émet un événement
lorsque l'utilisateur en choisit une.

```typescript
@Input() active: AmbientSound = 'silence';
@Output() select = new EventEmitter<AmbientSound>();
```

## Intégration dans la page Timer

La page Timer intègre désormais le sélecteur de sons et un curseur de
volume.

```html
<ion-list>
  <ion-list-header>Ambiance sonore</ion-list-header>
  <ion-item>
    <app-sound-picker
      [active]="audioService.currentSound"
      (select)="selectSound($event)"
    />
  </ion-item>
  <ion-item>
    <ion-icon slot="start" name="musical-notes" />
    <ion-label>Volume</ion-label>
    <ion-range
      slot="end"
      [value]="audioService.volume"
      (ionChange)="changeVolume($event.detail.value)"
      min="0" max="1" step="0.05"
    />
  </ion-item>
</ion-list>
```

Le `AudioService` est injecté dans le constructeur de `TimerPage`. La
sonnerie de fin est déclenchée automatiquement lorsque le timer passe à
l'état `completed`.

```typescript
this.sub = timerService.status$.subscribe((s) => {
  // ...
  if (s.state === 'completed') {
    this.audioService.playBell();
  }
});
```

## Exercice

1. Ajoutez une sixième ambiance « Vent » en combinant un bruit blanc
   filtré par un filtre passe-haut (`BiquadFilterNode`).
2. Permettez à l'utilisateur de prévisualiser une ambiance sans lancer
   le timer (balise `(mouseenter)` sur les chips).
3. Créez un bouton « Couper le son » qui met le volume à zéro sans
   changer la sélection d'ambiance.
