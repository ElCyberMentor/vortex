# Données, sécurité, secrets, intégrations

## Données enregistrées (`localStorage` du navigateur, rien d'autre)
| Clé | Valeur | Défaut |
|---|---|---|
| `bh-lang` | code langue (`en`…`hi`) ; écrite à chaque `applyLang`, donc dès le chargement | `en` |
| `bh-music-playing-v2` | `"true"` / `"false"` ; écrite à chaque bascule | `true` |
| `bh-music-volume` | nombre `0`-`1` en texte | `0.35` |

Le suffixe `-v2` ignore les préférences de l'ancienne clé, depuis que la musique est activée par défaut. Changer le sens d'une clé = nouveau nom.

Pas de cookie, pas d'IndexedDB, pas de télémétrie.

## Routes d'API et messages
Aucune route, aucun WebSocket, aucun `postMessage`. Ressources servies : `/` (`index.html`) et `/assets/orbite-secrete.mp3` (chemin **relatif** dans le HTML, obligatoire car le site est sous `/vortex/`).

## Sécurité et secrets
- **Aucun secret** dans le projet ni nécessaire à l'exécution.
- Le dépôt GitHub est **public** et tout son contenu est servi par GitHub Pages (fiches comprises si commitées) : n'y écrire aucune information privée.
- Pousser sur GitHub utilise une clé SSH de la machine, via l'alias d'hôte `github.com-elcybermentor` de `~/.ssh/config`. La clé n'est pas dans le dépôt.
- `innerHTML` n'est utilisé qu'avec les chaînes fixes d'`I18N` (`<b>`, `<br>`). Ne jamais y injecter de saisie ou de donnée externe.
- Liens externes en `target="_blank" rel="noopener"`.

## Intégrations externes (aucune à l'exécution)
| Élément | Nature |
|---|---|
| Article : Hlavacek-Larrondo, J. et al. (2026), « JWST reveals how black holes are fed », ApJL, doi:10.3847/2041-8213/ae81ae | liens `https://iopscience.iop.org/article/10.3847/2041-8213/ae81ae` et `https://doi.org/10.3847/2041-8213/ae81ae` |
| Musique « Orbite Secrète » | générée avec Suno (métadonnées du MP3), créditée « / SUNO » |
| Crédit IA | « Claude Fable 5 (Anthropic) » dans `credit` des 10 langues |
| GitHub Pages | hébergement, voir [deploiement.md](deploiement.md) |

## Doublons à garder synchronisés
- Référence de l'article : `#paper-link`, `.cite` du panneau, `README.md`.
- Textes `a1`-`a4` anglais et « gratitude » : `README.md`.
- Couleurs : variables CSS ↔ `COL_*` (hex en dur en JS) ↔ `.grad-bar`.
- Défauts : `checked`/`value` HTML ↔ variables JS (`layerVisible`, `speed=0.8`, `musicShouldPlay`, `lastMusicVolume=.35`, `camPerView`, `autoOrbit`).
- Point de rupture 640px : CSS ↔ `matchMedia` JS.
- Textes d'aide `HELP_UI` ↔ comportements réels des gestes et touches.

## Incohérence à connaître
`README.md` dit que la visualisation s'inspire d'observations de **NGC 1275 (Persée)** ; l'application présente **NGC 4696 (Centaure)** et ne cite NGC 1275 que comme « structure similaire ». Ne pas « corriger » sans confirmation d'Eric.
