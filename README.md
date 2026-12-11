
# La boîte à excuses du dev
TP3 Automatisation — BUT INFO 3. Suivez l'énoncé du TP.
## Équipe
| Nom             | Rôle                                |<br>
|TOPAL Fatih      | Propriétaire Git & les 1ères parties|<br>
|FEISTHAUER Simon | les 2èmes parties |<br>
## Production
URL : https://vercel.com/capitainekiwi88-glitchs-projects/boite-a-excuse-du-dev/8vwLvcxMjjqALDQCEJyRiM3F1jGZ
## Lancer le projet en local


```text
podman volume create excuses-data

podman run -d \ --name excuses-db \ -e POSTGRES_USER=excuses \ -e POSTGRES_PASSWORD=excuses \ -e POSTGRES_DB=excuses \ -v excuses-data:/var/lib/postgresql/data \ -p 5432:5432 \ docker.io/library/postgres:16


podman exec -i excuses-db psql -U excuses -d excuses < db/schema.sql podman exec -i excuses-db psql -U excuses -d excuses < db/seed.sql
```

npm install

npm run dev


## Tests à la main
Pour chaque fonctionnalité : « conforme » ou « écart constaté » (décrivez l'écart).
| Fonctionnalité | Local | Production |
| ------------------------------ | -------- | -------- |
| F1 — Lister les excuses        | Conforme | Conforme |
| F2 — Ajouter une excuse        | Conforme | Conforme |
| F3 — Voter                     | Conforme | Conforme |
| F5 — Dégainer une excuse       | Conforme | Conforme |
| F6 — Filtrer par catégorie     | Conforme | Conforme |
| F7 — Point de santé            | Conforme | Conforme |
## Réponses aux questions de la partie 1
Les excuses sont toujours présents après la suppression car
elle sont enregistrées dans le volume Podman (excuses-data).
Le fichier .env.local est un fichier .env bloqué par le .gitignore.
Elle copie .env.example afin d'avoir le template des données à
renseigner sur un poste pour que l'application fonctionne.
## Capture : fusion bloquée par la CI

https://github.com/capitainekiwi88-glitch/boite-a-excuse-du-dev/pull/9
