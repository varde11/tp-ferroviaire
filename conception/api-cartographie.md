# API de la bibliothèque cartographie-lib

Point d'entrée unique : l'interface `CartographieService`
(package `fr.cours.info.tp.ferroviaire.cartographie.services`).

## Gares

| Méthode | Rôle | Erreurs |
|---|---|---|
| `Gare creerGare(String nom, int nombreQuais)` | Ajoute une gare au réseau | nom vide ou déjà pris, moins d'un quai |
| `Gare modifierGare(String nom, String nouveauNom, int nombreQuais)` | Modifie une gare | gare inconnue, nouveau nom déjà pris |
| `void supprimerGare(String nom)` | Retire une gare | gare inconnue ou encore reliée à un chemin de fer |
| `Optional<Gare> rechercherGare(String nom)` | Cherche une gare | aucune |
| `List<Gare> listerGares()` | Liste les gares | aucune |

## Chemins de fer, voies et aiguillages

| Méthode | Rôle | Erreurs |
|---|---|---|
| `CheminDeFer creerCheminDeFer(String id, double distanceKm)` | Crée un chemin de fer | identifiant déjà pris, distance négative ou nulle |
| `CheminDeFer modifierCheminDeFer(String id, double distanceKm)` | Change la distance | chemin inconnu, distance négative ou nulle |
| `void supprimerCheminDeFer(String id)` | Supprime le chemin, ses voies et leurs aiguillages, et libère les chemins raccordés | chemin inconnu |
| `List<CheminDeFer> listerCheminsDeFer()` | Liste les chemins de fer | aucune |
| `Voie ajouterVoie(String idChemin, int numero, int vitesseMaxKmh)` | Ajoute une voie | chemin inconnu, numéro déjà pris, vitesse négative ou nulle |
| `void supprimerVoie(String idChemin, int numero)` | Supprime une voie | voie inconnue |
| `Aiguillage creerAiguillage(Voie origine, Voie destination)` | Permet de passer d'une voie à l'autre | voie absente du réseau, voies identiques ou sans point commun, aiguillage déjà créé |

## Associations

| Méthode | Rôle | Erreurs |
|---|---|---|
| `void associerGare(String idChemin, String nomGare)` | Place une gare à une extrémité libre du chemin | chemin ou gare inconnu, aucune extrémité libre, gare déjà rattachée |
| `Jonction associerChemins(String idChemin1, String idChemin2)` | Raccorde deux chemins bout à bout, sans gare | chemin inconnu ou donné deux fois, aucune extrémité libre |

## Calculs

| Méthode | Rôle | Erreurs |
|---|---|---|
| `double calculerDistance(List<CheminDeFer> chemins)` | Additionne les distances d'une succession de chemins | chemins qui ne se suivent pas |
| `Optional<Itineraire> rechercherItineraire(String depart, String arrivee)` | Trouve l'itinéraire le plus court, par des chemins ayant au moins une voie | gare inconnue, gares identiques ; vide si les gares ne sont pas reliées |

Toutes les erreurs sont signalées par `CartographieException` (non vérifiée).

## Exemple : scénario 1

```java
service.creerGare("B", 1);

service.creerCheminDeFer("AB", 80);
service.ajouterVoie("AB", 1, 160);
service.associerGare("AB", "B");

service.creerCheminDeFer("BC", 120);
service.ajouterVoie("BC", 1, 160);
service.ajouterVoie("BC", 2, 220);
service.associerGare("BC", "B");
```
