# Rendu 3D : scène, particules, caméra, lancer de rayons

Source des shaders : [shaders.md](shaders.md).

## Contexte WebGL 1
`{antialias:true, alpha:false, powerPreference:'high-performance'}`. Mélange additif `SRC_ALPHA, ONE`, pas de test de profondeur (lueurs cumulées, l'ordre de dessin importe peu sauf pour le fond).

- Projection : champ vertical 50°, near 0.1, far 520.
- Résolution : `min(devicePixelRatio, 2)` en schéma ; **1 en vue artistique** (le lancer de rayons coûte 210 pas par pixel).
- `uMaxPointSize = min(max matériel, 34)`.
- `uBoost = 1 + clamp((radius-25)/150, 0, 1)*1.4` : compense l'affaiblissement des lueurs quand la caméra s'éloigne.
- Œil = `rotate(cam.q, [0,0,radius])`, cible = origine, haut = `rotate(cam.q, [0,1,0])`. Axe Y = axe des jets ; le disque est dans le plan XZ.

## Constantes d'échelle (stylisées, pas à l'échelle)
`CAVITY_Y=4.2, CAVITY_RX=2.0, CAVITY_RY=2.7, CAVITY_RZ=2.0` · `DISK_R_MIN=0.34, DISK_R_MAX=1.05` (= « 618 pc ») · `ATMO_R_MIN=3.6, ATMO_R_MAX=9.2`.

Chaque groupe = `{count, pos, col, size}` + 3 tampons. `rand(a,b)` uniforme avec `Math.random()` (pas de graine : la scène diffère à chaque chargement).

## Groupes de particules
Couleurs en RVB 0-1. `dir` = direction uniforme sur la sphère.

| Groupe | Nombre | Position | Couleur | Taille |
|---|---|---|---|---|
| `stars` | 700 | `dir × rand(230,340)` | `b,b,1.05b`, b=rand(.5,1) | 26-52 |
| `galaxy` | 5200 | r=`1.7+12.6·random^2.1`, y×0.78 | (1, .9, .72)×`(.34+.95·conc)·rand(.55,1)`, `conc=(1-(r-1.7)/12.6)^1.8` | 2.0-3.6 |
| `nebula` (art) | 2200 | spirale, r=`1.2+12·√random`, voir ci-dessous | dégradé | 24-60 |
| `universe` | 3216 | 36 galaxies proches ×46 pts + 52 lointaines ×30 pts | voir ci-dessous | |
| `atmo` | 2100 | r=`3.6+5.6·random^.62`, y×0.72, retirage (≤18) si dans une cavité | mix(WARM, HOT, min(1.3t,1)) ×(.55,.55,.6) | 1.1-2.4 |
| `filaments` | 2400 (8×300) | Bézier spiralée | HOT→WARM (t<.5)→COLD | `(1.3+1.3t)·fondu` |
| `disk` | 1500 | r=`.34+.71·√random`, y=`rand(-1,1)·.045·(1.4-r/1.05)` | mix(WARM, COLD, t radial) | 1.0-1.9 |
| `accretion` | 160 | r=rand(.1,.28) | mix(HOT, WARM, random·.6) | 1.0-1.8 |
| `boundaryRing` | 150 | cercle r=1.05, y=0 | accent | 1.15 |
| `jets` | 680 (340 par pôle) | cône le long de Y | mix(JET, blanc, max(0,.5-.7t)) | `(1+(1-t)·1.4)·fondu` |
| `bh` | 2 | origine (jamais envoyée, voir Anomalie) | blanc ; (.75,.85,1) | 3 et 9 |

**Cavités** : deux ellipsoïdes centrés en `y=±4.2`, demi-axes (2, 2.7, 2), vidés dans l'atmosphère (creusés par les jets).

**Nebula** : `phase = θ + 2.1·ln r`, `w = .5+.5·cos(2·phase)`, rejet si `random > .25+.75w` (bras traînants, sens opposé à la rotation) ; hauteur `(random×3 - 1.5)·(.5+.06r)` ; couleur avec `tR=(r-1.2)/12` : [1,.97,.88]→[.96,.58,.72] jusqu'à .25, puis →[.44,.50,.98] ; luminosité `(.14+.34(1-tR))·rand(.55,1)·(.6+.4w)`.

**Universe** : proches R=rand(26,54), taille du groupe s=rand(1,2.8), éclat rand(.55,.95) ; lointaines R=rand(60,175), s=rand(2.2,6.5), éclat rand(.40,.70). 45 % de disques (bleu [.72,.80,1], plan aléatoire, rayon `s·√random`, épaisseur ±.07s), sinon ellipsoïdes (chaud [1,.88,.70], `s·random^1.6`, y×.8). Point 0 de chaque galaxie = noyau (éclat ×1.6 ; taille 6-9 proche, 20-30 lointaine ; autres 3-5.5 et 12-22).

**Filaments** (8 brins) : direction avec |y|≤.72 ; p0 = dir×rand(7.6,9) ; p3 = rayon `.34+rand(.05,.25)`, même azimut que p0, y=±.05 ; p1 = p0×rand(.55,.7) + bruit (±1.4, ±1, ±1.4) ; p2 = p0×rand(.25,.4) (y encore ×.5) + bruit (±1, ±.6, ±1) ; puis rotation autour de Y de `t²·spiral·2π`, `spiral=±rand(.7,1.6)`.

## Animation (par image)
| Groupe | Formule |
|---|---|
| atmo | `wob = sin(0.4·simTime + jitter)·0.06` ; x,z ×(1+.02wob) ; y +.3wob |
| filaments | `t = (phase + simTime·0.055·speed) % 1`, speed .75-1.25 ; fondu `min(1,9t)·min(1,9(1-t))` |
| jets | `t = (phase + simTime·0.35·speed) % 1`, speed .7-1.3 ; y=`±(.15+6.3t)` ; écart `spread·6t²`, spread .02-.16 ; fondu `min(1,10t)·(1-.75t)` |
| galaxy, nebula | rotation Y à `0.012 rad` par unité de simTime (nebula en art seulement) |
| disk | `ω = 0.62/√r` (képlérien) |
| accretion | `ω = 1.5/√r` ; y = `sin(3·angle+i)·.015` |

## Ordre de dessin
- **Schéma** : clear, stars, universe, galaxy, atmo, filaments, disk+accretion+boundaryRing, jets, bh. `uShadowR=0`.
- **Artistique** : quad plein écran (lancer de rayons, sans mélange), puis universe, nebula+galaxy (couche gal), atmo, filaments, jets. `uShadowR=2.6/3` : les particules situées derrière le trou noir et dans son ombre sont effacées.

## Lancer de rayons (vue artistique)
Trou noir de Schwarzschild en unités rs = 1. `CINE_SCALE=3` (unités monde → rs), focale `2.1`. 210 pas, pas `clamp(.11r,.045,.85)`, déviation `-1.5·h²/r⁵ · p`. Capture si r<1, abandon si r²>4000. Disque dans le plan y=0 entre **2.6 et 13** rs, opacité restante ×0.30 à chaque traversée, asymétrie Doppler bornée à [0.28, 2.4] et élevée au carré. Halo de photons `exp(-|rmin-1.5|·3)·0.30`, étoiles procédurales, tone mapping `1-exp(-1.15c)`, gamma `0.4545`.

## Anomalie connue
`bh` n'a **aucun `uploadPos`** : son tampon de positions est vide, le marqueur du trou noir n'est pas dessiné (vérifié dans le navigateur le 2026-12-29 : `INVALID_OPERATION` sur ce seul appel, avertissement répété en console « Vertex buffer is not big enough » ; la légende « Trou noir supermassif » a une pastille blanche). Non corrigé ; à reproduire ou corriger sur décision explicite.
