# Chanterelle — proposition de site internet pour la commune

Proposition de site internet pour la commune de Chanterelle (Cantal, 15190), sur le modèle du site de
[Saint-Bonnet-de-Condat](https://saint-bonnet-de-condat.fr/), publiée avec GitHub Pages :
https://victorleblondd.github.io/chanterelle/

L'ancien site de la commune, chanterelle-cantal.fr, n'est plus en ligne (« page introuvable » au 29 décembre 2026).
Tant que la mairie n'a pas adopté la proposition (`proposition: true` dans `_config.yml`), chaque page affiche
un bandeau « Proposition de site internet », le site n'est pas référencé par les moteurs de recherche et les
mentions légales sont au nom de l'auteur de la proposition.

GitHub construit le site automatiquement (Jekyll) à chaque modification de la branche `main`.
Aucune installation n'est nécessaire.

## Sources des contenus

- Les informations publiées par la mairie (relevées le 29 décembre 2026) : avis, affichage légal, coordonnées et horaires ; sa page Facebook ; l'annuaire de l'administration Service-Public (fiche modifiée le 26 octobre 2026).
- Le Répertoire national des élus (version du 20 novembre 2026) : le conseil municipal élu le 15 mars 2026 et la déléguée au conseil communautaire ; la base nationale des intercommunalités (Banatic) : les groupements dont la commune est membre.
- L'Insee (population municipale 2025, en vigueur au 1er janvier 2027), la base Cassini de l'EHESS (recensements anciens), l'API Découpage administratif (superficie, communes voisines), l'IGN (altitude du bourg), OpenStreetMap (hameaux, nom occitan) et Wikipédia (altitudes extrêmes).
- Le Journal officiel et le répertoire Sirene (associations) ; le Géoportail de l'urbanisme (carte communale) ; l'ancien site de la commune, d'après les moteurs de recherche (salle des fêtes, tri des déchets, monument à saint Christophe, gîte de Lascombes).
- Déribier du Châtelet, *Dictionnaire statistique du département du Cantal*, 1855 (transcription de Geneawiki) ; Émile Amé, *Dictionnaire topographique du département du Cantal*, 1897 (DicoTopo, CTHS).
- L'Association Albert Monier et Cantal Passion (vie et œuvre du photographe) ; Cantal Destination, Destination Haut Cantal et Gîtes de France (Espace Albert Monier, boucle du Bac, hébergements).
- La communauté de communes du Pays Gentiane (déchetteries, France Services, Relais petite enfance, CLIC, transports) ; l'annuaire Service-Public (France Services et gendarmerie de Condat) ; le bulletin municipal de Saint-Bonnet-de-Condat, hiver 2026-2027 (cabinet dentaire, téléphone de la déchetterie de Condat).
- Santé.fr (pharmacie, maison de santé), le ministère chargé de la Santé (réseaux d'eau potable), l'annuaire de l'éducation et VigiEau (sécheresse, consulté le 29 décembre 2026).

## À confirmer avec la mairie

- **Jour d'ouverture** : le site indique le jeudi, 8 h 30 – 12 h et 13 h 30 – 17 h, d'après la fiche de la mairie du 29 octobre 2026. L'annuaire Service-Public donne encore « mercredi, 9 h – 17 h » : à faire corriger.
- **Affiche des congés de fin d'année** : le téléphone et le courriel qui y figurent ne sont pas ceux de Chanterelle, et l'horaire diffère un peu (jeudi, 8 h – 17 h). L'avis est donc repris en texte, sans l'affiche.
- **Ancien site** : l'adresse chanterelle-cantal.fr est encore réservée (jusqu'au 17 octobre 2027) et figure toujours sur les fiches de la commune. À qui appartient-elle ? Peut-elle servir au nouveau site ?
- **Orthographe des noms des élus** : le Répertoire national des élus les donne sans accents ; « Vaisseyre » et « Veisseyre » y sont deux noms différents.
- **Église Saint-Fabien** : l'ancien site la datait du XVIe siècle ; le *Dictionnaire statistique* de 1855 dit que l'ancienne chapelle a été démolie et que les habitants « viennent de construire » l'église. Le site suit le dictionnaire.
- **Salle des fêtes** : capacité (80 personnes) et photographies d'Albert Monier exposées, d'après l'ancien site et l'association. Les anciens tarifs (200 € sans vaisselle, 250 € avec) ne sont pas repris.
- **Monument à saint Christophe** : emplacement exact, et lien avec la croix du même nom.
- **Associations actives** : le site cite les associations sans dissolution connue (comité des fêtes, Association Albert Monier, Les Baccarets, chasse). Non citées, à vérifier : l'association du communal de Labro (1993), La Pétanque des gars du Bac (1987), le groupement d'employeurs agricoles du Cézallier (2013).
- **Commerces et producteurs** : aucun n'est cité, faute de source récente (l'hôtel-restaurant du bourg est fermé d'après le répertoire Sirene ; Lou Vidalou, à Parpaleix, est à confirmer).
- **Hébergements** : le gîte à la ferme n° 795 de Gîtes de France n'est pas cité, car sa fiche n'est plus accessible au 29 décembre 2026. Est-il toujours en location ?
- Les jours de collecte des ordures ménagères, l'école et le collège de rattachement.

## Ajouter un avis « Infos & Alertes »

1. Ouvrir `_data/infos_alertes.yml` et copier le modèle (en tête du fichier) **tout en haut de la liste** :
   date, type (`alerte` ou `info`), thème (`eau`, `travaux` ou `vie`), titre, résumé, et le texte de l'avis.
2. Si l'avis est une affiche : déposer le PDF dans le dossier `documents/infos-alertes/`, nommé
   `AAAA-MM-JJ-sujet-court.pdf` (sans accents ni espaces), indiquer son nom dans le champ `pdf`
   et recopier toutes ses informations dans le champ `texte`.

L'avis apparaît alors sur la page Infos & Alertes et, s'il fait partie des trois plus récents, sur l'accueil.
Une alerte récente s'affiche aussi en bandeau rouge sur l'accueil pendant 3 jours
(ou jusqu'à la date indiquée dans `bandeau_jusquau`). Les filtres par thème apparaissent dès qu'il y a
des avis d'au moins deux thèmes.

**Affiche disponible en ligne (image ou PDF) :** au lieu de déposer le fichier, ajouter une ligne
`adresse  documents/infos-alertes/AAAA-MM-JJ-sujet.pdf` dans `outils/fichiers-a-recuperer.txt`.
GitHub télécharge le fichier, convertit une image en PDF A4 et l'ajoute au site
(`.github/workflows/recuperer-fichiers.yml`). Plusieurs images séparées par `|` donnent un PDF de plusieurs pages.
Les affiches où figurent des personnes restent en texte, sans PDF.

## Annoncer une fermeture ou un événement important

Ouvrir `_data/annonce.yml` : le message s'affiche en bandeau sur l'accueil et en haut de la page Mairie, jusqu'au
dernier jour indiqué (`jusquau`), puis disparaît tout seul. Au 29 décembre 2026, il annonce les congés de la mairie
(réouverture le jeudi 7 janvier 2027).

## Ajouter une séance du conseil municipal

Ouvrir `_data/elus.yml` et remplacer `seances: []` par la séance (modèle dans le fichier) : date, date affichée
et points de l'ordre du jour. Les séances suivantes s'ajoutent **en tête de la liste**. Elles apparaissent sur la
page Conseil municipal (`/conseil-municipal/#seances`).

## Ajouter un rendez-vous à l'agenda

Ouvrir `_data/agenda.yml` et ajouter le rendez-vous à sa place, dans l'ordre chronologique : date, date de fin
(facultative), date affichée, titre, détail et lieu (facultatifs). Tant que la liste est vide (`[]`), remplacer
cette ligne par le rendez-vous. Les six prochains rendez-vous s'affichent sur l'accueil (la rubrique n'apparaît
que s'il y en a), tous sur la page Vie locale ; un rendez-vous passé disparaît tout seul le lendemain.

## Ajouter un document à l'affichage légal

1. Déposer le PDF dans le dossier `documents/affichage-legal/`, nommé `AAAA-MM-JJ-sujet-court.pdf`
   (ou ajouter son adresse dans `outils/fichiers-a-recuperer.txt`).
2. Ouvrir `_data/affichage_legal.yml` et copier le modèle **en tête de la liste `documents`** :
   date de publication, type (`compte-rendu`, `deliberation`, `proces-verbal`, `convocation`,
   `arrete-municipal`, `arrete-prefectoral` ou `divers`), numéro (facultatif), titre, nom du PDF,
   et le texte du document quand le PDF est un scan.

Les filtres par type apparaissent à partir de deux documents. Les années proposées se règlent
dans le même fichier (`annees`) ; le filtre « Année » n'apparaît qu'à partir de deux années.

## Photos de l'accueil

Le bandeau de l'accueil fait défiler trois photos (`index.html`, section `heros`) : le bourg et l'église, la mairie
et la Rhue. Le cadrage de chaque photo se règle dans `assets/css/site.css` (`.heros-diapo--…`).
Le défilement s'arrête avec le bouton pause, au survol, et d'office si le visiteur a demandé moins d'animations.

## Sécheresse

Les encadrés « Sécheresse » (pages Infos & Alertes et Vie pratique) se règlent dans `_data/secheresse.yml` :
`actif: true` avec le niveau et l'arrêté en vigueur (d'après vigieau.gouv.fr), `actif: false` quand les
restrictions sont levées (situation au 29 décembre 2026).

## Publier une version (Release)

Pour marquer une version importante, ajouter un fichier `outils/versions/vX.Y.Z.md`
(par exemple `v1.0.0.md`) : titre, commit marqué, puis les notes.
GitHub crée alors la Release correspondante (`.github/workflows/publier-version.yml`).

## Modifier les informations

| À modifier | Fichier |
|---|---|
| Adresse, téléphone, courriel, page Facebook, horaires de la mairie | `_data/mairie.yml` |
| Maire, adjointe, conseillers, séances du conseil | `_data/elus.yml` |
| Rendez-vous | `_data/agenda.yml` |
| Menu principal | `_data/navigation.yml` |
| Bandeau d'annonce temporaire (texte, dernier jour d'affichage) | `_data/annonce.yml` |
| Encadrés « Sécheresse » (afficher ou masquer, niveau, arrêté) | `_data/secheresse.yml` |
| Pages | `mairie.html`, `vie-pratique.html`, `vie-locale.html`, `decouvrir.html`… |
| Apparence | `assets/css/site.css` (augmenter le numéro `?v=` dans `_includes/head.html` à chaque changement) |
| Proposition / site adopté par la commune | `_config.yml` (`proposition`) |

## Le jour où la mairie adopte le site

1. Dans `_config.yml`, passer `proposition` à `false` (le bandeau disparaît, le site devient référençable
   et les mentions légales passent au nom de la commune).
2. Avec un nom de domaine (au nom de la mairie) : ajouter un fichier `CNAME` contenant le domaine, mettre `url`
   sur `https://le-domaine.fr` et `baseurl` sur `""`, puis configurer la zone DNS (comme pour Saint-Bonnet-de-Condat).

## Organisation

- `_layouts/` : gabarits communs des pages
- `_includes/` : éléments réutilisés (avis, agenda, horaires, icônes, dates en français)
- `assets/images/` : photos (bourg, mairie, Rhue, église) et blason du Cantal
- `documents/infos-alertes/` : avis en PDF
- `documents/affichage-legal/` : documents de l'affichage légal en PDF

## Crédits

- Photographies du [bourg](https://commons.wikimedia.org/wiki/File:Chanterelle_15_-centre-bourg_20200812-01.jpg), de la [mairie](https://commons.wikimedia.org/wiki/File:Chanterelle_15_-_mairie_20200812.jpg) et de l'[église Saint-Fabien](https://commons.wikimedia.org/wiki/File:Chanterelle_15_-_%C3%A9glise_Saint-Fabien_20200812-01.jpg) : Pymouss, Wikimedia Commons, licence CC BY-SA 4.0, images réduites (celle du bourg est aussi recadrée).
- Photographies de la Rhue, [en amont](https://commons.wikimedia.org/wiki/File:Rhue_Chanterelle_D678_amont.JPG) et [en aval](https://commons.wikimedia.org/wiki/File:Rhue_Chanterelle_D678_aval.JPG) du pont : Père Igor, Wikimedia Commons, licence CC BY-SA 4.0, images réduites et recadrées.
- Blason du Cantal : dessin de Gretaz et contributeurs (Wikimedia Commons), licence CC BY-SA 3.0, image adaptée.
