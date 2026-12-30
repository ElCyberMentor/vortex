# Architecture et flux de données

## Vue d'ensemble
Application web statique monopage : **un seul fichier `index.html`** (HTML + CSS + JS en ligne) et un MP3. Aucune dépendance, aucun build, aucun `package.json`, aucun CDN, aucun appel réseau autre que le chargement de la page et de `assets/orbite-secrete.mp3`. Pas de serveur applicatif, pas d'API, pas de compte, pas de base de données.

Il n'y a qu'**une** version (web, bureau et mobile dans le même code) : aucune application Mac ou native à synchroniser.

Pourquoi : la page doit s'héberger telle quelle sur GitHub Pages et fonctionner en ouvrant un simple serveur statique.

## Ordre d'exécution du script (IIFE `(function(){ "use strict"; … })()`)
L'ordre compte, ne pas le changer sans relire les dépendances :

1. **i18n** : `I18N`, `NATIVE`, `SRC`, `MUSIC_UI`, `HELP_UI`, puis `renderHelp`, `refreshLangOptions`, `updateCredit`, `applyLang`. La langue est lue dans `localStorage` et `applyLang()` est appelée immédiatement.
2. **Musique** : état, écouteurs, `startMusic()`.
3. **WebGL** : contexte sur `#scene`. **Si absent** : affiche `#fallback`, masque `#veil`, puis `return`. Tout ce qui suit (scène, gestes, boutons, panneau glissant) n'est alors pas initialisé ; la langue et la musique fonctionnent encore.
4. Programmes de shaders (particules, puis lancer de rayons).
5. Fonctions mathématiques (matrices, quaternions), groupes de particules.
6. Génération aléatoire des particules (une fois, au chargement).
7. Caméra et gestes.
8. Interface (mode de rendu, couches, lecture, vitesse, orbite auto).
9. `resize()`, boucle `frame()`, masquage du voile.
10. Panneau glissant.

`applyLang()` s'exécute avant que `musicShouldPlay` et `playing` soient affectés (variables `var` hissées, valant `undefined`). D'où les tests `typeof musicShouldPlay === 'boolean'` et `typeof playing === 'undefined'`. Ne pas passer en `let`/`const` sans réordonner.

## Flux de données
```
localStorage ──► langue, musique (lecture/pause, volume)
entrées (pointeur, molette, gestes Safari, clavier, contrôles)
   └─► état JS en mémoire : cam, transition, renderMode, layerVisible, playing, speed, autoOrbit
requestAnimationFrame → frame(now)
   simTime += dt*speed  (si playing)
   updateCamera → eye/up → matrice de vue
   positions des particules recalculées en JS → tampons WebGL → dessin
```

## Fichiers
| Fichier | Rôle |
|---|---|
| `index.html` | Toute l'application |
| `assets/orbite-secrete.mp3` | Musique de fond en boucle |
| `README.md` | Présentation publique, remerciements, texte « à propos » (en anglais) |
| `.claude/launch.json` | Serveur local `scratch-static` : `python3 -m http.server 8743` |
| `docs/` | Ces fiches |

## Repères dans `index.html` (au 2026-12-29, les numéros bougent : chercher par nom)
| Bloc | Lignes env. |
|---|---|
| CSS | 7-328 |
| HTML | 330-462 |
| Textes (`I18N`, `MUSIC_UI`, `HELP_UI`) | 468-890 |
| `applyLang` et aide | 891-989 |
| Musique | 991-1076 |
| Shaders | 1089-1279 |
| Maths et particules | 1281-1673 |
| Caméra et gestes | 1675-1865 |
| Interface, redimensionnement, boucle | 1867-2141 |
| Panneau glissant | 2143-2218 |
