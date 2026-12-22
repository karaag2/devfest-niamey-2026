# DevFest Niamey 2026

Page d'accueil du DevFest Niamey 2026, l'événement annuel de GDG Niamey.
Site statique en HTML, CSS et JavaScript : **pas de build, pas de framework, pas de dépendance**.

**Aperçu de la version de travail :** https://devfest-yeah.vercel.app (site pas encore publié officiellement)

![Page d'accueil du DevFest Niamey 2026](docs/apercu.webp)

## Ce que fait la page

- **Programme filtrable** par parcours, compte à rebours et ajout à l'agenda (fichier `.ics`).
- **Générateur de badge** personnalisé, dessiné dans le navigateur et exporté en PNG.
- **Contenu piloté par un seul fichier** : une information manquante masque son bloc au lieu d'afficher un texte inventé.
- **Pensée pour un réseau lent** : images WebP, vidéos chargées au défilement et coupées en mode économie de données.
- **Accessible** : navigation au clavier, repères ARIA, respect de `prefers-reduced-motion`.

## Organisation du code

```
index.html          structure + contenu éditorial (titres, textes)
js/config.js        TOUTES les données de l'événement (date, programme, speakers, FAQ, liens…)
js/main.js          rendu de la config, animations, vidéos, accessibilité
js/fx.js            confettis, pluie, easter eggs clavier, API console
js/terminal.js      le petit terminal de la section « Code »
js/badge.js         générateur de badge (canvas → PNG)
css/base.css        design tokens, typo, composants
css/sections.css    mise en page section par section
media/              dérivés optimisés (WebP, MP4 légers) — générés, ne pas éditer
assets/             originaux fournis — jamais modifiés
scripts/            encodage des médias
418.html, humans.txt
```

## Lancer en local

```bash
python3 -m http.server 5173
```

puis http://localhost:5173. (Ouvrir `index.html` directement fonctionne aussi.)

## Changer les infos de l'événement

Tout est dans **`js/config.js`** : `event` (date, lieu, lien de billetterie, e-mail, carte), `stats`,
`tracks`, `agenda`, `speakers`, `partners`, `faq`, `socials`. Les textes sont injectés avec `textContent`
(pas de HTML à échapper).

Rien d'inventé en ligne : un champ vide masque le bloc qui va avec, et le bloc réapparaît dès qu'il est rempli.

- `event.ticketUrl` vide → le talon affiche « Billetterie bientôt ouverte », les boutons mènent à `#billet`
- `event.email` vide → rubrique « Écrire » et question « proposer un talk » masquées
- `socials: []` → rubrique « Suivre » masquée
- `speakers: []` → la section « Les voix » affiche « Line-up annoncé bientôt » (relie ensuite chaque session
  avec `speaker: "s1"`)
- `partners: []` → section partenaires masquée
- `agendaDraft: true` → mention « programme provisoire » au-dessus du programme
- `stats` → uniquement des chiffres vérifiables (ajoute le nombre réel de participant·es quand tu l'as)
- pages légales : `mentions-legales.html` et `confidentialite.html`, champs `TODO` à remplir
- le **logo** : `assets/logo-devfest.svg` n'était pas dans le dossier fourni. Le fichier est référencé dans
  `index.html` ; en son absence la page affiche « GDG Niamey » en texte. Dépose le SVG officiel au même
  endroit (il n'est pas redessiné ici).

Le compte à rebours, le fichier `.ics` (« Ajouter à mon agenda ») et le fuseau horaire se calculent
depuis `event.dateISO` / `event.endISO`.

## Régénérer les médias

Si les originaux de `assets/` changent :

```bash
bash scripts/encode-video.sh    # boucles vidéo légères + première image (ffmpeg requis)
python3 scripts/optimize.py     # WebP, détourages à canal alpha, textures, posters (Pillow + numpy)
python3 scripts/key-cross.py assets/videos/V03_agadez-cross-microchip_loop_9x16.mp4 media/video/V03_agadez-cross-cutout
                                # croix d'Agadez détourée (WebM alpha + HEVC alpha pour Safari)
```

Les vraies photos du DevFest Niamey 2025 (photo de groupe, salle, speaker, kakémono, scène) sont dans
`media/photos/`. Pour en changer, remplace les fichiers en gardant les noms.

Choix de conception : 16×9 sur desktop, 9×16 sur mobile (≤ 820 px) ; l'image A correspondante sert de
poster. Les détourages B01/B02/B04–B06 sont fournis en JPG sur fond blanc : ils reçoivent un vrai canal
alpha ; B03 et B07 restent sur blanc et sont fondus via `mix-blend-mode: multiply`.

## Performance & accessibilité

- Les vidéos sont chargées au scroll (`IntersectionObserver`), muettes, en
  boucle, `preload="none"`, mises en pause hors écran. Une seule (hero) démarre, après `load`.
- Désactivées si `prefers-reduced-motion`, `Save-Data` ou connexion 2G, et via le bouton pause global (⏸,
  mémorisé en `localStorage`).
- Polices auto-hébergées (sous-ensembles latins), aucun appel tiers.
- Lien d'évitement, repères ARIA, focus visible, `radiogroup` au clavier, accordéons `inert`, zones `aria-live`,
  repli `<noscript>`.

## Easter eggs (spoilers 🍵)

<details>
<summary>Déplier</summary>

- **Console du navigateur** : bannière, puis `devfest.help()` (`compile()`, `agenda()`, `speakers()`, `the()`, `billet()`, `indices()`).
- **Konami code** (↑ ↑ ↓ ↓ ← → ← → B A) : mode festival.
- Taper **`the`** / **`tea`** / **`thé`** : pluie de feuilles de thé.
- Taper **`niamey`** : la ville compile.
- **5 clics sur le logo** : mode debug (contours de chaque boîte) ; 5 de plus pour sortir.
- Cliquer le **chiffre** d'une statistique : décimal → binaire → hexadécimal.
- Cliquer le **compte à rebours** : il change de format.
- Le **terminal** de la section « Code » (`aide`, `sudo`, `git log`, `rm -rf /`, `cat humans.txt`…).
- Cliquer l'**avion en papier** du hero.
- Cliquer le **wax** du pied de page.
- `418.html` (« Je suis une théière ») et `humans.txt`.
- Le commentaire en haut du code source d'`index.html`.

</details>

## Statut

Pas encore publié ni mis à jour. Le site a été préparé pour l'édition du 29 novembre 2026 ; ses pages affichent encore le 21 novembre, une date à corriger avant publication. Lieu de l'édition : [à confirmer].
