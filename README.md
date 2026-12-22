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

## Prérequis

- Java 21
- Maven 3.9 ou plus récent

## Construction

`gestion-app` dépend de `cartographie-lib`, à installer en premier dans le dépôt Maven local :

```bash
git clone https://github.com/varde11/cartographie-lib.git
cd cartographie-lib
mvn install
```
