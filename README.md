# cartes

Pyramides de tuiles Deep Zoom des cartes anciennes présentées sur
[French Names in Australia](https://www.frenchnamesaustralia.com/) — publiées par GitHub Pages
et affichées par `map-viewer.html` du site principal.

Ce dépôt ne contient que des images : aucun code, aucune page.

## Contenu

| Dossier      | Carte                                              | Dimensions         | Niveaux | Tuiles |
|--------------|----------------------------------------------------|--------------------|---------|--------|
| `freycinet/` | Carte générale de la Nouvelle Hollande (1808–1811)  | 20 135 × 13 078 px | 16      | 5 515  |
| `flinders/`  | General Chart of Terra Australis or Australia (1814) | 23 305 × 17 002 px | 16      | 8 279  |
| `beautemps/` | Carte générale de la Nouvelle Hollande et des archipels du Grand Océan (1807) | 11 686 × 8 146 px | 15 | 1 977 |

## Fonds géoréférencés

`fonds/<carte>/{z}/{x}/{y}.webp` : les mêmes cartes, mais calées sur leur quadrillage gravé et
retaillées en tuiles Web Mercator (norme XYZ), pour se superposer à une carte moderne dans
Leaflet, QGIS ou MapLibre. Elles alimentent la colonne « Carte » du panneau des expéditions de `map.html`.

| Dossier            | Zooms | Tuiles | Calage                                                        |
|--------------------|-------|--------|---------------------------------------------------------------|
| `fonds/freycinet/` | 3 à 9 | 8 760  | quadrillage gravé, rectifié par surfaces de Coons ; contrôle sur le tropique du Capricorne à 0,2′ ; correction locale sur la Terre de Diémen et les îles au sud du détroit de Bass (234 tuiles) |
| `fonds/beautemps/` | 3 à 8 | 4 810  | quadrillage de 10° ; pliure de reliure corrigée (jusqu'à 59 km) ; tropique à 4′, route des frégates gravée conforme aux tables de Rossel ; corrections locales sur la Tasmanie (79 tuiles) et du golfe Huon aux îles Françaises (47 tuiles) |
| `fonds/beautemps-canal/` | 8 à 13 | 894 | carte particulière du canal d'Entrecasteaux (pl. 4) : bordure graduée à la minute, puis recalage affine sur les fiches du site (0,7 km en médiane) |
| `fonds/flinders/`  | 3 à 9 | 7 468  | quadrillage de 5°, longitudes de Greenwich ; 135° en double filet ; déformation du papier corrigée (jusqu'à 11,5 km) |

**Correction de Freycinet sur la Tasmanie.** Calée sur son quadrillage, la carte place la Terre de Diémen
trop à l'est, de 5 à 35 km. Elle y est recalée sur la côte moderne à partir de 55 amers (16,4 km d'écart
médian avant, 0,9 km après), et la correction s'annule en mer : le continent ne bouge pas. Scripts et tuiles
d'origine dans `02_Cartes/fond_leaflet_freycinet/`, méthode dans son sous-dossier `tasmanie/`.

Au-delà du zoom 9, la couche est agrandie (`maxNativeZoom: 9`). Les longitudes de Freycinet
sont comptées depuis Paris : on ajoute 2°20′14″ pour passer à Greenwich, d'où les bornes
`[[-45, 97.34], [-5, 167.34]]`. Celles de Flinders le sont déjà depuis Greenwich : bornes
`[[-44.5, 102.5], [-6.5, 165.5]]`, voir `02_Cartes/fond_leaflet_flinders/LISEZMOI.md`. La méthode et les contrôles sont détaillés dans le
`LISEZMOI.md` de `02_Cartes/fond_leaflet_freycinet/`, qui conserve aussi les scripts
de calage.

La carte de Beautemps-Beaupré franchit l'antiméridien (Nouvelle-Zélande, Tonga) : ses tuiles
sont repliées (x modulo 2^z) et la couche se déclare **sans option `bounds`**, qui la couperait
à 180°. Voir `02_Cartes/fond_leaflet_beautemps/LISEZMOI.md`.

**Cartes détaillées.** Une carte particulière prend le relais de la carte générale à partir du
zoom 8, sur la zone qu'elle couvre. Contrairement aux cartes générales, elle est recalée sur la
géographie moderne, et la carte générale reçoit une correction locale pour que la bascule se fasse
sans saut. Premier cas : `fonds/beautemps-canal/` (`minZoom: 8, maxNativeZoom: 13`, bornes
`[[-43.80, 146.70], [-42.55, 147.85]]`), l'intérieur non levé étant transparent. La méthode est
décrite dans `02_Cartes/fond_leaflet_beautemps/canal/LISEZMOI.md` et
`02_Cartes/fond_leaflet_beautemps/tasmanie/LISEZMOI.md`.

## Convention

Une carte par dossier, au format Deep Zoom (DZI) :

    <carte>/<carte>.dzi          descripteur (dimensions, format, taille des tuiles)
    <carte>/<carte>_files/<niveau>/<colonne>_<ligne>.jpg

La visionneuse embarque les dimensions de chaque carte et n'appelle donc jamais le `.dzi` :
seules les tuiles sont téléchargées, comme de simples images. Le `.dzi` est conservé pour
les autres lecteurs Deep Zoom.

## Ajouter une carte

    python3 tiler.py <image> <carte>   # voir « 02_Cartes/outils/tiler.py »

puis déposer `<carte>.dzi` et `<carte>_files/` dans un nouveau dossier `<carte>/`, et déclarer
la carte dans `CARTES` au début de `map-viewer.html`. Les tuiles ne changent jamais une fois
générées : un seul envoi suffit.

## Sources et licence

Freycinet et Flinders proviennent de la [David Rumsey Map Collection](https://www.davidrumsey.com/),
sous licence **CC BY-NC-SA 3.0** : usage non commercial, avec mention de la source.
Beautemps-Beaupré provient de la [National Library of Australia](https://nla.gov.au/nla.obj-230810237/view)
(MAP Ra 82). Chaque carte cite sa source dans le cartel de la visionneuse.
