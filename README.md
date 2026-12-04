
# Gestion des tâches

Application web permettant d'ajouter des tâches, de les afficher et de les marquer comme terminées.

## Répartition de l'équipe

| Rôle | Mission |
|---|---|
| M1 | HTML - index.html |
| M2 | CSS - style.css |
| M3 | JavaScript - script.js |
| M4 | Intégration - README.md |

## Fonctionnalités

- Ajouter une tâche
- Afficher les tâches
- Marquer une tâche comme terminée
- Afficher le nombre de tâches restantes

## Intégration continue (CI)

![CI](https://github.com/kejom29/groupe-KoffiElisee-taches/actions/workflows/ci.yml/badge.svg)

## Utilisation avec Docker

### Construire l'image Docker

```bash
docker build -t test-taches .
```

### Lancer le conteneur

```bash
docker run --rm -d -p 8081:80 test-taches
```

### Lancer avec Docker Compose

```bash
docker compose up -d --build
```

L'application sera accessible à l'adresse :

http://localhost:8080

### Arrêter les services Docker Compose

```bash
docker compose down
```
