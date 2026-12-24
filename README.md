# TP API et outillage : réseau ferroviaire

Application de gestion d'un réseau ferroviaire : cartographie, trains, trajets et réservations.

## Les composants

| Dépôt | Rôle |
|---|---|
| [cartographie-lib](https://github.com/varde11/cartographie-lib) | Bibliothèque Java : gares, chemins de fer, voies, aiguillages, itinéraires |
| [gestion-app](https://github.com/varde11/gestion-app) | Application des gestionnaires : base de données, API REST et pages web (port 8080) |
| [usager-app](https://github.com/varde11/usager-app) | Application des usagers : recherche et réservation de trajets (port 8081) |

## Conception

- Diagrammes de classe : [vue d'ensemble](conception/diagrammes/1-vue-ensemble.png), [cartographie-lib](conception/diagrammes/2-cartographie-lib.png), [gestion-app](conception/diagrammes/3-gestion-app.png), [usager-app](conception/diagrammes/4-usager-app.png)
- [API de la bibliothèque cartographie](conception/api-cartographie.md)
- [Contrat OpenAPI](conception/openapi/openapi-spec-ferroviaire.json) entre l'application usager et l'application gestionnaire
- [Points du sujet à discuter avec l'enseignant](conception/questions-enseignant.md)

## Prérequis

- Java 21
- Maven 3.9 ou plus récent

## Lancement

Cloner les trois dépôts dans le même dossier :

```bash
git clone https://github.com/varde11/cartographie-lib.git
git clone https://github.com/varde11/gestion-app.git
git clone https://github.com/varde11/usager-app.git
```

1. Installer la bibliothèque dans le dépôt Maven local, car `gestion-app` en dépend :

   ```bash
   cd cartographie-lib
   mvn install
   ```

2. Lancer l'application gestionnaire, puis ouvrir <http://localhost:8080> :

   ```bash
   cd gestion-app
   mvn spring-boot:run
   ```

3. Dans un autre terminal, lancer l'application usager, puis ouvrir <http://localhost:8081> :

   ```bash
   cd usager-app
   mvn spring-boot:run
   ```

Si le port 8080 est déjà pris, en choisir un autre et l'indiquer à l'application usager :

```bash
SERVER_PORT=18080 mvn spring-boot:run                        # dans gestion-app
GESTION_URL=http://localhost:18080 mvn spring-boot:run       # dans usager-app
```

Sous PowerShell, définir d'abord la variable : `$env:SERVER_PORT = "18080"`.

## Jouer les scénarios du sujet

Au démarrage, `gestion-app` joue les scénarios 1 à 3. La base est en mémoire : tout est recréé à chaque lancement.

| Scénario | Où le voir ou le rejouer |
|---|---|
| 1. Gare Laval, un quai, reliée à deux chemins de fer (une et deux voies) | <http://localhost:8080/ihm/reseau> |
| 2. TER de trois wagons (20, 20 et 30 places) | <http://localhost:8080/ihm/train?matricule=TER-1> |
| 3. Trajets Le Mans – Laval – Rennes à 8 h, et retour à 18 h, sur les sept prochains jours | <http://localhost:8080/ihm/trajets> |
| 4. Deux usagers partent de Rennes à 18 h, l'un vers Laval, l'autre vers Le Mans | Faire les deux réservations sur <http://localhost:8081> |

Pour démarrer sans ces données : `ferroviaire.demo=false` dans `application.properties`.

## Tests

`mvn test` dans chaque projet. La collection [Bruno](bruno) appelle l'API REST des deux applications lancées, avec l'environnement `local`.

## Règles retenues et limites

- La durée d'une étape est calculée à la vitesse permise à la fois par la voie et par le train, arrondie à la minute supérieure.
- Sans chemin imposé, le trajet suit l'itinéraire le plus court, sur la voie la plus rapide. Un trajet est refusé si un train circule en sens inverse sur la même voie au même moment, ou si son train est déjà pris.
- Une place libérée à une gare peut être réservée pour la suite du trajet.
- Un trajet réservé ne peut plus être modifié ni supprimé.
- L'occupation des quais et la présence d'aiguillages entre les voies successives d'un trajet ne sont pas vérifiées.
- Il n'y a pas d'authentification : les pages des gestionnaires sont ouvertes à tous.
