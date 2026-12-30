# Interface : écrans, états, dimensions, couleurs

Source exacte du HTML/CSS : [markup-css.md](markup-css.md). Textes : [textes.md](textes.md). Comportements : [regles.md](regles.md).

Un seul écran : la scène 3D plein écran (`canvas#scene`) avec des éléments superposés.

## Couleurs (variables CSS)
| Variable | Valeur | Usage | Doublon en JS / ailleurs |
|---|---|---|---|
| `--void` | `#05070d` | fond | `gl.clearColor(0.02,0.028,0.052,1)` (proche) |
| `--panel-bg` | `rgba(12,17,31,0.74)` | panneau | options du `select` : fond `#0c111f` |
| `--panel-border` | `rgba(126,146,196,0.22)` | | |
| `--hairline` | `rgba(140,158,199,0.30)` | filets | |
| `--text-1` | `#e9edf7` | texte | |
| `--text-2` | `#9aa6c4` | secondaire | |
| `--text-3-solid` | `#6b7594` | tertiaire | |
| `--phase-hot` | `#bfe3ff` | plasma chaud | `COL_HOT`, `.grad-bar` |
| `--phase-warm` | `#ff9d52` | gaz ionisé | `COL_WARM`, `.grad-bar` (55 %) |
| `--phase-cold` | `#ef4d8f` | gaz froid | `COL_COLD`, `.grad-bar` |
| `--jet` | `#b48cff` | jets | `COL_JET` |
| `--accent` | `#5fd4c8` | accent | `COL_ACCENT` (anneau 618 pc) |
| `--accent-dim` | `rgba(95,212,200,0.32)` | | |

Polices système : titres `--font-display` (serif italique), corps `--font-body`, étiquettes `--font-mono`.

## Éléments
| Élément | Position | Contenu |
|---|---|---|
| `#veil` | plein écran, z 50 | `…` puis `I18N.veil` ; masqué (fondu 0,6 s) avant la première image |
| `#fallback` | plein écran | `fbT` (gras) + `fbB`, seulement sans WebGL |
| `header#masthead` | haut gauche, z 10, `max-width:min(420px,78vw)`, sans événements pointeur | crédit `#credit` (`credit` + ` / SUNO`, préfixé « ✦ »), `kicker`, `title` (h1, 1,28rem italique), `sub`, lien article |
| `a#paper-link` | fixe bas gauche (1.1rem / 1rem), z 11 | `SRC[lang]` + référence en anglais (non traduite) + « ↗ », nouvel onglet |
| `div#console` | bas droite (1rem), **290px**, `max-height:calc(100vh - 4.8rem)`, rayon 10px, flou 14px | panneau de réglages |

## Contenu du panneau, dans l'ordre
| Bloc | Contrôle (`id`) | Défaut |
|---|---|---|
| Poignée | `#sheet-handle` (barre 38×4px), `aria-label="Toggle panel"` (non traduit) | panneau levé |
| Langue | pastille « 🌐 XX » + `select#lang-select` transparent par-dessus | `en` |
| `render` | `#mode-schema`, `#mode-art` (libellé + sous-titre à 60 % d'opacité) | schéma actif |
| | interrupteur `#tg-camview` (`camView`) | coché |
| `legend` | pastilles hot, warm, cold, jet, bh ; barre dégradée ; `~10⁸ K`, `~10³–10⁴ K`, `~10–100 K` | — |
| `layers` | `#tg-atmo`, `#tg-fil`, `#tg-disk` (ligne `#row-disk`), `#tg-jet`, `#tg-gal`, `#tg-uni` | cochés sauf gal et uni |
| `anim` | `#btn-play` (Pause/Lecture), `#btn-reset` | en lecture |
| | curseur `#speed` min 0.01, max 3, pas 0.01 ; `#speed-val` | 0.8, « 0.8× » |
| | `#tg-auto` (`autoRot`) | coché |
| Musique | `#music-volume` 0-100 pas 1 + `#music-value` ; `#music-toggle` + `#music-label` | 35 %, coché |
| `views` | `#view-univ` (`vUni` / `~Mpc`), `#view-wide` (`vWide` / `vWideSub`), `#view-disk` (`vDisk` / `~618 pc`) | vue d'ensemble active |
| `details.info` (`about`) | aide (clavier puis gestes, grille 2 colonnes, 1 sous 380px), puis `about-1..3`, « gratitude », `about-4`, référence avec liens + `— NGC 1275 (Perseus): similar structure.` | replié |

## États visuels
- `body.fullscreen` : masthead et panneau invisibles (fondu 0,35 s). Le lien article est dans le masthead, donc masqué aussi.
- `.console.lowered` : seule la poignée reste visible, corps à opacité 0.
- `.console.sheet-dragging` : transitions coupées pendant le glissement.
- `#row-disk.dimmed` (vue artistique) : opacité 0,32, inactif.
- `.view-btn.active` : bordure et texte accent, fond accent-dim.
- `#scene.dragging` : curseur `grabbing` (sinon `grab`).

## Points de rupture
- `≤640px` : panneau pleine largeur (`calc(100vw - 1.6rem)`, marges .8rem), `max-height:50vh`, 14px ; interrupteurs 42×24 ; boutons et textes agrandis ; lien article en flux sous le texte ; ligne de langue glissable. **La même valeur 640px est codée en JS** (`matchMedia` dans le panneau glissant).
- `≤420px` : typographies réduites, panneau 13px.
- `prefers-reduced-motion` : voir [regles.md](regles.md).

## Langues
`en fr es pt de ru zh ja ar hi`. En `ar`, `dir="rtl"` sur `#masthead`, `#console`, `#fallback` (sinon `ltr`). Liste déroulante : la langue courante s'affiche `XX`, les autres `XX · Nom natif`. `<html lang="fr">` est statique et n'est jamais mis à jour.

Ajouter une langue = 6 endroits : `<option>`, `I18N`, `NATIVE`, `SRC`, `MUSIC_UI`, `HELP_UI`.

`applyLang` change aussi `document.title` (`doc`), l'`aria-label` du canvas, et `#about-reconstruction-label` = `about` sans tout ce qui précède le « / ».
