# 🎮 Sky Striker - Mini Shoot'em Up

Un jeu de shoot'em up vertical inspiré des jeux arcade des années 1990-2000 (style Raiden/Strikers 1945), réalisé en **HTML5/CSS3/JavaScript vanilla** sans dépendances externes.

## 📋 Caractéristiques

### 🎯 Gameplay
- ✈️ Contrôlez un vaisseau futuriste vu du dessus
- 🔫 Tir automatique avec système de power-ups
- 👾 Trois types d'ennemis: vaisseaux, tanks, tourelles
- 💣 Projectiles à esquiver
- 📈 Difficulté progressive

### 🧨 Mécaniques
- ❤️ Système de 3 vies
- 🎖️ Score affiché en temps réel
- 📊 Niveaux qui augmentent tous les 10 ennemis détruits
- ⚡ Multiplicateur de score selon la difficulté

### 🎁 Bonus
- 🌟 **Tir Rapide** - Améliore vos tirs jusqu'à 3 niveaux
- 💜 **Bombe** - Nettoie l'écran de tous les ennemis
- ❤️ **Soin** - Restaure une vie

### 📱 Responsive
- 🖥️ **Desktop**: Clavier + Souris
- 📱 **Mobile**: Joystick virtuel + Bouton tactile

## 🚀 Comment Jouer

### Contrôles Desktop
| Touche | Action |
|--------|--------|
| ↑↓←→ | Se déplacer |
| ESPACE | Tirer |
| Souris | Positionnement (optionnel) |
| Clic | Tirer (optionnel) |

### Contrôles Mobile
- 🕹️ **Joystick à gauche** - Se déplacer
- 🔥 **Bouton rouge à droite** - Tirer
- ⛶ **Bouton coin haut-droit** - Fullscreen

## 💻 Installation

### Option 1: Ouvrir directement
Télécharge `index.html` et ouvre-le dans ton navigateur!

### Option 2: Serveur local
```bash
# Avec Python 3
python -m http.server 8000

# Avec Node.js (http-server)
npx http-server

# Accès: http://localhost:8000
```

## 🎨 Architecture du Code

```
index.html (850+ lignes)
├── CSS
│   ├── Responsive design
│   ├── Animations
│   └── Contrôles tactiles
├── JavaScript
│   ├── Classes: Player, Enemy, Projectile, Powerup
│   ├── Système de collision
│   ├── Gestion d'événements (clavier + tactile)
│   └── Boucle de jeu (60 FPS)
└── HTML
    ├── Canvas 400x600px
    ├── HUD (Score, Vies, Niveau)
    └── Contrôles tactiles virtuels
```

## 📊 Stats

- **Taille**: Fichier unique (~850 lignes)
- **Dépendances**: Aucune ❌
- **Navigateurs**: Chrome, Firefox, Safari, Edge
- **Performance**: 60 FPS

## 🎮 Mécanique de Difficuté

- Niveau 1: Niveau de base
- Tous les 10 ennemis détruits → Niveau +1
- Chaque niveau augmente la difficulté de 20%
- Spawn d'ennemis accélère avec la difficulté

## 🔧 Personnalisation Facile

Modifiez ces variables pour ajuster le jeu:

```javascript
// Configuration (ligne ~395)
const CANVAS_WIDTH = 400;
const CANVAS_HEIGHT = 600;
const FPS = 60;

// État du jeu (ligne ~408)
let gameState = {
    isRunning: true,
    score: 0,
    lives: 3,  // ← Vies initiales
    level: 1,
    enemiesDefeated: 0,
    difficulty: 1
};

// Classe Player (ligne ~426)
this.fireRate = 8; // ← Vitesse de tir (moins = plus rapide)
this.shootLevel = 1; // ← Niveau de tir initial
```

## 🚀 Améliorations Possibles

- [ ] Système de sons/musique
- [ ] Boss de fin de niveau
- [ ] Patterns d'ennemis spécifiques
- [ ] Multiplayer local
- [ ] Sauvegarde du meilleur score
- [ ] Particules et effets visuels avancés
- [ ] Différents modes de jeu
- [ ] Shop de skins

## 📜 Licence

Libre d'utilisation. Crédits optionnels. 😊

## 🎬 Crédits

Créé avec ❤️ en vanilla JavaScript

---

**Joue et amuse-toi!** 🎮✨
