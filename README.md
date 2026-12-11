# La boîte à excuses du dev

TP3 Automatisation — BUT INFO 3. Suivez l'énoncé du TP.

## Équipe

| Nom | Rôle |
|TOPAL Fatih | Propriétaire Git & les 1ères parties|
|FEISTHAUER Simon | les 2èmes parties |

## Production

URL : _à compléter_

## Lancer le projet en local

_À compléter : commandes Podman (volume, conteneur, scripts SQL), `.env.local`, `npm install`, `npm run dev`._

## Tests à la main

Pour chaque fonctionnalité : « conforme » ou « écart constaté » (décrivez l'écart).

| Fonctionnalité             | Local | Production |
| -------------------------- | ----- | ---------- |
| F1 — Lister les excuses    |       |            |
| F2 — Ajouter une excuse    |       |            |
| F3 — Voter                 |       |            |
| F5 — Dégainer une excuse   |       |            |
| F6 — Filtrer par catégorie |       |            |
| F7 — Point de santé        |       |            |

## Réponses aux questions de la partie 1

Les excuses sont toujours présents après la suppression car
elle sont enregistrées dans le volume Podman (excuses-data).

Le fichier .env.local est un fichier .env bloqué par le .gitignore.
Elle copie .env.example afin d'avoir le template des données à
renseigner sur un poste pour que l'application fonctionne.

## Capture : fusion bloquée par la CI

_À compléter._
