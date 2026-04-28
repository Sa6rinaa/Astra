# 🚀 ASTRA — Site d'Exploration Spatiale

> *Au-delà de l'horizon stellaire*

Un site web immersif et esthétique sur le thème de l'exploration spatiale, construit avec **Three.js** pour le rendu 3D et du CSS/JS vanilla pour l'interface.

---

## ✨ Aperçu

ASTRA est une landing page fictive d'une agence d'exploration spatiale en 2047. Le site combine une scène Three.js interactive avec un design éditorial raffiné pour créer une expérience visuelle mémorable.

---

## 🎨 Choix Esthétiques

### Direction artistique
Le site adopte une esthétique **luxe spatial** — sobre, sombre et élégante. L'inspiration vient des grands magazines d'architecture et des interfaces de films de science-fiction (Interstellar, Arrival). On cherche à évoquer le vertige et le mystère de l'espace, pas la pop-culture.

### Palette de couleurs
| Rôle | Couleur | Hex |
|------|---------|-----|
| Fond principal | Noir quasi-absolu | `#02020a` |
| Or principal | Accent doré chaleureux | `#c9a84c` |
| Or clair | Titres italiques | `#e8c97a` |
| Argent | Texte secondaire | `#a8b4c8` |
| Blanc cassé | Texte principal | `#f0eee8` |

### Typographie
- **Syncopate** — Logotype et navigation (condensé, majuscules, espacé) → sentiment de précision technique
- **Cormorant Garamond** — Titres principaux (fin, classique, avec italiques) → élégance et profondeur
- **Space Mono** — Labels, données, annotations → référence au code et aux instruments scientifiques

### Grain & texture
Un overlay SVG subtil (`opacity: 0.035`) est appliqué sur toute la page pour simuler du grain photographique — cela réchauffe l'image et évite l'aspect trop "digital propre".

---

## 🌌 Scène Three.js — Détails techniques

La scène 3D est composée de plusieurs calques superposés :

### 1. Champ d'étoiles (`StarField`)
- **8 000 points** répartis aléatoirement dans un espace de 1 800 unités
- **Shader personnalisé** pour le scintillement : chaque étoile oscille légèrement en taille via `sin(time + position)`
- **3 teintes** : blanc pur (majorité), or doux (15%), bleu froid (10%)
- Rendu en `AdditiveBlending` pour l'effet lumineux

### 2. Planète centrale
- `SphereGeometry(14, 64, 64)` — haute résolution pour les courbes lisses
- **Fragment shader procédural** : génère les "continents" et variations de couleur via `noise()` (bruit de valeur 2D)
- Animation du shader : décalage UV en fonction du temps → rotation visuelle des nuages
- **Effet Fresnel** : bord de la planète plus lumineux, simulant une atmosphère diffusante
- Reflets dorés ponctuels via un bruit appliqué en puissance 5

### 3. Atmosphère (glow)
- Sphère légèrement plus grande (`r=16.5`) par-dessus la planète
- Shader Fresnel pur : opaque aux bords, transparent au centre → anneau de lumière bleue
- `BlendMode: Additive` + `depthWrite: false`

### 4. Anneaux orbitaux
- 3 `TorusGeometry` concentriques de rayons 22, 30 et 40
- Opacités décroissantes pour un effet de profondeur
- Légèrement inclinés (`rotation.x = π/2.2`) pour éviter la vue de dessus plate

### 5. Lune en orbite
- `SphereGeometry(2.2)` avec `MeshStandardMaterial` gris-argenté
- Position calculée chaque frame via `cos/sin(time * 0.3)` → orbite circulaire
- Décalage vertical `sin(angle * 0.5)` pour un plan orbital incliné

### 6. Ceinture d'astéroïdes
- 1 200 points distribués en anneau autour de la planète (rayon ~35, variation ±4)
- `PointsMaterial` semi-transparent en blending additif

### 7. Nébuleuse de fond
- 600 points sur une demi-sphère lointaine (r entre 60 et 110)
- Couleurs violettes/bleues graduées par teinte aléatoire

### Éclairage
- `PointLight` blanc chaud (`#fff5e0`, intensité 3) positionné en haut-gauche → simule une étoile-soleil hors champ
- `AmbientLight` bleu nuit (`#0a0a20`) très sombre pour les ombres douces

---

## 🖱️ Interactivité

### Curseur personnalisé
Le curseur CSS natif est masqué (`cursor: none`). Deux éléments le remplacent :
- **Point doré** (10px) — suit la souris instantanément
- **Anneau** (36px) — suit avec un léger retard (transition `0.4s cubic-bezier`)

### Parallaxe souris
La scène 3D entière pivote doucement en réponse à la position de la souris :
```js
targetRotY += (mouse.x * 0.06 - targetRotY) * 0.04;  // lerp doux
scene.rotation.y = targetRotY;
```
L'axe X est limité (`* 0.03`) pour éviter le retournement.

### Auto-rotation
Une légère rotation automatique (`+= 0.0008` rad/frame) donne vie à la scène même sans interaction.

---

## 📁 Structure des fichiers

```
astra/
├── index.html       ← Tout le site (HTML + CSS + JS inline)
└── README.md        ← Ce fichier
```

Le projet est volontairement **monofichier** pour faciliter le déploiement et le partage. Aucune dépendance locale : Three.js est chargé via CDN Cloudflare.

---

## 🚀 Lancement

```bash
# Option 1 — Ouvrir directement
open index.html

# Option 2 — Serveur local (recommandé)
npx serve .
# ou
python3 -m http.server 8080
```

> ⚠️ Certains navigateurs bloquent les modules ES avec le protocole `file://`. Utiliser un serveur local est préférable.

---

## 🛠️ Dépendances

| Librairie | Version | Source |
|-----------|---------|--------|
| Three.js | r128 | cdnjs.cloudflare.com |
| Cormorant Garamond | — | Google Fonts |
| Syncopate | — | Google Fonts |
| Space Mono | — | Google Fonts |

Aucun bundler, aucun framework, aucune installation npm requise.

---

## 🧩 Personnalisation rapide

### Changer les couleurs de la planète
Dans le shader `fragmentShader` de la planète, modifiez les uniforms :
```js
colorA: { value: new THREE.Color(0x0a0a2e) },  // couleur sombre
colorB: { value: new THREE.Color(0x1a1040) },  // couleur intermédiaire
colorC: { value: new THREE.Color(0x0d2050) },  // couleur lumineuse
```

### Vitesse d'orbite de la lune
```js
const moonAngle = t * 0.3;  // augmenter pour accélérer
```

### Nombre d'étoiles
```js
const starCount = 8000;  // modifier selon les performances souhaitées
```

### Position de la planète
```js
planet.position.set(15, -5, 0);  // x, y, z
```

---

## 🎯 Performances

- **GPU** : Les shaders procéduraux sont calculés sur GPU — très efficaces
- **CPU** : Calcul de position de la lune uniquement (simple trigonométrie)
- **Mémoire** : ~9 000 vertices + 1 800 points particules → léger
- **Target** : 60 FPS sur hardware moderne, 30+ FPS sur mobile

---

## 📐 Compatibilité navigateurs

| Navigateur | Support |
|------------|---------|
| Chrome 90+ | ✅ Complet |
| Firefox 88+ | ✅ Complet |
| Safari 14+ | ✅ Complet |
| Edge 90+ | ✅ Complet |
| Mobile (iOS/Android) | ⚠️ Fonctionnel, performances variables |

---

## 💡 Inspirations & références

- **Esthétique** : A-Z Type foundry, Bottega Veneta digital, Interstellar (film)
- **3D** : Three.js Journey (Bruno Simon), The Pudding dataviz
- **Typographie** : Cormorant par Christian Thalmann (Google Fonts)

---

*Fait avec Three.js, de la curiosité, et beaucoup de noir.*

```
    · · ✦ · · ✦ · · ✦ · · ✦ · · ✦ · ·
```
