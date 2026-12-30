# Vortex — NGC 4696, comment un trou noir se nourrit

## But
Visualisation 3D pédagogique de l'alimentation d'un trou noir supermassif (article JWST, Hlavacek-Larrondo et al. 2026), en 10 langues, avec musique. En ligne : https://elcybermentor.github.io/vortex/

## Règle de documentation (prioritaire)
**Toute modification du code met à jour, dans le même changement, la fiche concernée de `docs/` (et ce fichier si la carte, les commandes ou les pièges changent).** Une documentation périmée induit les sessions suivantes en erreur. Inutile de relire tout le code : partir d'ici.

## Architecture
- Un seul fichier `index.html` (CSS + HTML + JS en ligne, IIFE ES5), plus `assets/orbite-secrete.mp3`.
- Aucune dépendance, aucun build, aucun serveur, aucune API, aucun secret, aucun test automatisé.
- WebGL 1 : particules additives recalculées en JS à chaque image ; en vue artistique, un fragment shader lance des rayons autour d'un trou noir de Schwarzschild.
- Une seule version web (bureau et mobile), rien à synchroniser avec une app native.

## Carte des fichiers
| Fichier | Contenu |
|---|---|
| `index.html` | toute l'application |
| `assets/orbite-secrete.mp3` | musique en boucle (Suno), non reconstructible |
| `README.md` | présentation publique en anglais |
| `.claude/launch.json` | serveur local `scratch-static`, port 8743 |
| `docs/` | fiches détaillées |

## Pour modifier X, aller dans Y (chercher ces noms dans `index.html`)
| X | Y |
|---|---|
| Un texte | `I18N`, `HELP_UI`, `MUSIC_UI`, `SRC` (dans les **10** langues), `applyLang` |
| Ajouter une langue | `<option>`, `I18N`, `NATIVE`, `SRC`, `MUSIC_UI`, `HELP_UI` |
| Style, couleurs, mobile | `<style>` (`:root`, `@media`) |
| Contrôle du panneau | HTML `#console` + bloc « UI » du JS + texte dans `applyLang` |
| Particules, couleurs de la scène | « Scene scale constants » et groupes ; `COL_*` |
| Mouvement | `frame()` |
| Trou noir artistique | `CINE_FS`, `CINE_SCALE` |
| Points de vue, transitions | `UNIV`, `WIDE`, `CLOSE`, `CINE_VIEW`, `flyTo` |
| Gestes, taps, zoom | `handleSceneTap`, écouteurs `canvas`, `orbitBy`, `rollBy` |
| Musique | bloc « Background music » |
| Panneau glissant | `beginSheetDrag`, `endSheetDrag`, `bindSheetDragSurface` |

## Commandes
Lancer (aucune compilation) :
```bash
python3 -m http.server 8743
```
Déployer : fusionner dans `main` (pull request), GitHub Pages publie la racine automatiquement. Vérifier :
```bash
gh api repos/ElCyberMentor/vortex/pages/builds/latest --jq '{status,commit}'
```

## Pièges et règles
- Ne pas commiter ni pousser sans demande explicite.
- Dépôt **public**, tout est servi en ligne : aucune information privée.
- Pas de `.nojekyll` : jamais deux accolades ouvrantes consécutives ni accolade + `%` dans un `.md`.
- L'ordre du script compte : `applyLang` tourne avant les variables de musique et de lecture (`var` hissées, tests `typeof`).
- Sans WebGL, le script s'arrête après la musique.
- Défauts en double HTML/JS ; point de rupture 640px en CSS **et** JS ; référence de l'article en 3 endroits.
- Chemin du MP3 relatif (site servi sous `/vortex/`).
- Pause n'arrête pas l'orbite auto (voulu, voir commentaire du code).
- `innerHTML` réservé aux chaînes fixes d'`I18N`.
- Préférences : clés `bh-lang`, `bh-music-playing-v2`, `bh-music-volume`.

## Écarts connus (constatés, non corrigés)
- Le marqueur du trou noir (`bh`) n'envoie jamais ses positions : il n'est pas dessiné (avertissements WebGL en console).
- `#music-toggle` a un attribut `title` : info-bulle native, contraire à la règle d'Eric sur les tooltips.
- README : NGC 1275 ; application : NGC 4696.
- `<html lang="fr">` figé alors que la langue par défaut est l'anglais.

## Fiches : quand les ouvrir
| Fiche | Quand |
|---|---|
| [docs/architecture.md](docs/architecture.md) | structure du script, flux, repères de lignes |
| [docs/interface.md](docs/interface.md) | écran, contrôles, états, couleurs, dimensions, langues |
| [docs/regles.md](docs/regles.md) | gestes, seuils, délais, caméra, musique, erreurs |
| [docs/rendu-3d.md](docs/rendu-3d.md) | particules, formules d'animation, lancer de rayons |
| [docs/donnees-securite-integrations.md](docs/donnees-securite-integrations.md) | stockage, sécurité, externes, doublons |
| [docs/deploiement.md](docs/deploiement.md) | publier, prérequis, critères de fidélité |
| [docs/textes.md](docs/textes.md) (long) | textes exacts ; ne lire que la langue ou la clé utile |
| [docs/markup-css.md](docs/markup-css.md) | HTML et CSS exacts, pour reconstruire |
| [docs/shaders.md](docs/shaders.md) | sources GLSL exactes, pour reconstruire |
