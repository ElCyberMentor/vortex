# Déploiement, prérequis de reconstruction, critères de fidélité

## Lancer en local
```bash
python3 -m http.server 8743
```
puis `http://localhost:8743/` (configuration `scratch-static` de `.claude/launch.json`). Rien à compiler, aucun test automatisé.

## Déploiement
- Dépôt : `ElCyberMentor/vortex` (public), remote `git@github.com-elcybermentor:ElCyberMentor/vortex.git`.
- **GitHub Pages**, mode « legacy » : branche `main`, racine `/`, pas de workflow Actions, pas de domaine propre.
- URL : https://elcybermentor.github.io/vortex/
- Publier = fusionner dans `main` (les changements sont passés par des pull requests depuis `codex/add-music` ou `feature/first_create`). Le build part tout seul.
- Vérifier :
```bash
gh api repos/ElCyberMentor/vortex/pages/builds/latest --jq '{status,commit}'
```
```bash
curl -s https://elcybermentor.github.io/vortex/ | shasum -a 256
```
à comparer avec `shasum -a 256 index.html`.
- **Piège Jekyll** : pas de fichier `.nojekyll`, donc GitHub Pages passe les `.md` dans Liquid. Ne jamais écrire deux accolades ouvrantes consécutives, ni accolade suivie de `%`, dans une fiche : le build pourrait échouer.
- La branche locale `main` peut être en retard sur `origin/main` : faire `git fetch` avant de comparer.

## Ce qui doit exister avant de reconstruire
1. `assets/orbite-secrete.mp3` : **non reconstructible depuis la documentation**. 4 449 108 octets, 3 min 14,72 s, 48 kHz stéréo, SHA-256 `8e01b851b8f652aecdf69ac6cbca1a89accd55fb91361908ec20388c5e079783`, titre « Orbite Secrète », instrumental, Suno. À conserver (il est dans git).
2. Un dépôt GitHub avec Pages activé sur `main` / racine, et un accès SSH pour pousser.
3. Un navigateur avec WebGL 1 ; Python 3 pour le serveur local.

## Ordre de reconstruction conseillé
1. HTML et CSS ([markup-css.md](markup-css.md)).
2. Textes et `applyLang` ([textes.md](textes.md), [interface.md](interface.md)).
3. Musique ([regles.md](regles.md)).
4. Shaders, particules, boucle ([shaders.md](shaders.md), [rendu-3d.md](rendu-3d.md)).
5. Caméra, gestes, panneau ([regles.md](regles.md)).
6. Stockage et README ([donnees-securite-integrations.md](donnees-securite-integrations.md)).

## Critères de fidélité
La scène est aléatoire : comparer l'aspect et les valeurs, pas les pixels.

- [ ] Un seul `index.html`, aucune requête réseau hors page et MP3, console sans erreur JS (seul avertissement attendu : celui du marqueur `bh`, voir rendu-3d.md).
- [ ] Première visite : anglais, schéma, vue d'ensemble, couches galaxie et amas éteintes, vitesse 0.8×, volume 35 %, musique cochée.
- [ ] Les 10 langues changent tous les textes ; arabe en RTL ; le choix survit au rechargement.
- [ ] Voile puis scène : filaments bleu → orange → rose tombant vers le disque, deux jets violets verticaux, anneau turquoise au bord du disque, deux cavités dans l'atmosphère.
- [ ] Vue artistique : ombre noire, disque arqué au-dessus et en dessous, un côté plus brillant ; ligne « Disque » grisée.
- [ ] Les 3 points de vue avec transition ~1 s ; « Disque nucléaire » coupe l'atmosphère.
- [ ] Tap = interface masquée après 0,3 s ; double tap = musique ; glisser = orbite avec inertie ; molette et pincement = zoom borné ; torsion = roulis.
- [ ] Panneau : glisser, lancer, toucher la poignée, Entrée/Espace.
- [ ] ≤640px : panneau bas pleine largeur, 50vh, lien article sous le titre.
- [ ] Mouvement réduit : pas d'orbite auto, vitesse 0.40×, transitions instantanées.
- [ ] Sans WebGL : message de repli traduit.
