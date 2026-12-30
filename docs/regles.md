# Règles de comportement : gestes, seuils, délais, cas d'erreur

## Tap sur la scène
- Un appui n'est un « tap » que si : un seul pointeur, déplacement ≤ **9px** (`TAP_SLOP`), durée < **400ms** (`TAP_MS`).
- Tap simple : bascule `body.fullscreen` après **300ms** (`DOUBLE_TAP_MS`).
- Double tap (≤300ms et ≤**28px**) : bascule la musique, sans toucher à l'interface.
- Second tap trop loin : le premier s'applique tout de suite, le second devient candidat.

## Caméra
- Glisser (1 pointeur) : lacet `dx*0.0048`, tangage `-dy*0.0048` rad. Orbite libre par quaternion (pas de blocage aux pôles).
- Inertie au relâché : la dernière vitesse est appliquée à chaque image et multipliée par **0.9** (arrêt sous 1e-5). Elle est calculée par image, donc dépend de la fréquence d'écran.
- Deux doigts, simultanément : pincement (`radius *= ancienne/nouvelle distance`), rotation (roulis autour de l'axe de vue), déplacement du centre (orbite, même facteur 0.0048).
- Safari trackpad : `gesturechange` → roulis (ignoré si ≥2 pointeurs). `gesturestart` est bloqué sur tout le document pour empêcher le zoom de page.
- Molette : `factor = 1.003^deltaY`, puis `radius + (radius*factor - radius)*2.5`.
- Rayon borné : **0.8 à 250**.
- Toute action manuelle annule la transition en cours.
- Orbite auto : **0.048 rad/s**, indépendante du curseur de vitesse **et du bouton Pause**, suspendue pendant le glissement et les transitions, désactivée si mouvement réduit.

## Points de vue (`quatFromSpherical(theta, phi)`, rayon)
| Nom | theta, phi | rayon | Bouton | Atmosphère |
|---|---|---|---|---|
| `UNIV` | 0.9, 1.05 | 170 | Univers | activée |
| `WIDE` (départ) | 0.9, 1.15 | 16 | Vue d'ensemble, Réinitialiser | activée |
| `CLOSE` | 2.2, 0.42 | 3.4 | Disque nucléaire | **désactivée** |
| `CINE_VIEW` | 2.2, 1.42 | 6.2 | (caméra initiale de la vue artistique) | — |

Transition : **950ms** (1ms si mouvement réduit), `easeInOutCubic`, slerp sur l'orientation, lerp sur le rayon. « Réinitialiser » ne touche ni à la vitesse, ni au mode, ni aux autres couches.

## Mode de rendu
- `schema` (départ) ou `art`. Cliquer le mode actif ne fait rien.
- « Caméra par vue » cochée : chaque mode mémorise sa caméra et on y revient par transition (les boutons de vue perdent alors leur état actif). Décochée : caméra commune.
- Les couches sont **toujours** mémorisées par mode, même sans caméra par vue. Défaut `art` : les 6 couches actives. Défaut `schema` : gal et uni désactivées.
- En `art`, la couche disque est grisée (le disque vient du shader).

## Animation
- `dt` plafonné à **0.05 s** ; `simTime += dt*speed` seulement si lecture.
- Vitesse par défaut 0.8 (0.4 si mouvement réduit, affiché « 0.40× »).
- Format : `toFixed(2)`, on retire un 0 final, un « . » final devient « .0 » : `0.8×`, `1.0×`, `0.05×`.

## Musique
- `loop`, `preload="auto"`. Volume par défaut **0.35**, lecture souhaitée par défaut.
- L'autoplay est souvent bloqué : le premier `pointerdown` ou `keydown` (phase de capture) lance la lecture, une seule fois.
- Bascules : interrupteur, double tap sur la scène, barre d'espace.
- Espace : ignoré si répétition, ou si la cible est dans `button, input, select, textarea, a, summary, [role="button"], [contenteditable="true"]`.
- Effet de bord (déduit du code, non testé sur appareil) : si l'autoplay est bloqué et que la **première** action est justement une bascule (Espace, interrupteur, double tap), la musique démarre puis se met aussitôt en pause.

## Panneau glissant
- Surfaces : la poignée ; sur ≤640px, aussi la ligne de langue (hors pastille).
- Course : 0 à `hauteur panneau - hauteur poignée`.
- Mouvement si > **4px**. Au relâché : vitesse > **0.5px/ms** vers le bas = baisser ; < -0.5 = lever ; sinon lever si déplacement < moitié.
- Appui sans mouvement : bascule. Clavier sur la poignée : Entrée ou Espace.
- Panneau baissé : recalé à chaque redimensionnement (`ResizeObserver` + `resize`).
- L'état du panneau, le plein écran, le mode, les couches et la vitesse ne sont **pas** persistés.

## Cas d'erreur
| Cas | Comportement |
|---|---|
| Pas de WebGL | écran `#fallback`, pas de scène |
| Erreur de compilation shader | `console.error` seulement ; l'édition de liens n'est pas vérifiée |
| `localStorage` indisponible | ignoré (`try/catch`), défauts utilisés |
| Langue enregistrée inconnue | `en` (l'anglais même si le navigateur est en français : choix volontaire, commit `956b21e`) |
| Lecture audio refusée | promesse rejetée ignorée, réessai au premier geste |

Aucune fréquence serveur, aucun quota, aucune tâche planifiée.
