# Points du sujet à discuter avec l'enseignant

## Une branche par développeur (travail sur git)

- **Intérêt** : chacun avance et pousse sans gêner les autres ; `master` reste stable et ne reçoit que du travail terminé.
- **Inconvénient** : plus une branche vit longtemps, plus elle s'écarte de `master`. Les conflits grossissent et les problèmes d'intégration se découvrent tard. Une branche au nom d'une personne ne dit pas non plus ce qu'elle contient.
- **En pratique** : fusionner souvent, ramener régulièrement `master` dans sa branche, ou préférer une branche courte par fonctionnalité.

## `final`, constructeur ou setter, annotation sur l'attribut ou le constructeur

Le problème : avec `@Autowired` sur l'attribut, le test qui fait `new TrainService()` obtient un repository `null`, donc une `NullPointerException`.

| Injection | Conséquence |
|---|---|
| Par attribut | Courte à écrire, mais dépendance cachée, attribut non `final`, et réflexion nécessaire pour tester sans Spring |
| Par setter | Utile pour une dépendance facultative, mais l'objet peut exister incomplet et changer ensuite |
| Par constructeur | L'objet est toujours complet, l'attribut peut être `final`, et un test passe simplement un bouchon |

`final` garantit que la dépendance est fournie à la construction et ne change plus, ce qui compte pour un service partagé entre plusieurs requêtes. Les deux applications utilisent donc l'injection par constructeur. Avec un seul constructeur, `@Autowired` est facultatif ; il est gardé ici pour rester explicite.

## Fonctionnement des repositories JPA

- On écrit seulement une **interface** qui étend `CrudRepository<TrainDAO, Long>`. Au démarrage, Spring Data en crée l'implémentation (un proxy) et l'enregistre comme bean.
- `save`, `findById`, `delete` sont fournis. Pour les autres méthodes, la requête est **déduite du nom** : `findByMatricule` devient `where matricule = ?`. Si le nom ne suffit pas, `@Query` donne la requête en JPQL, comme dans `TrajetRepository.rechercher`.
- Dans une transaction, un objet lu est **suivi** par JPA : le modifier suffit, la mise à jour SQL part à la fin de la transaction. C'est pourquoi `TrainService.modifier` n'appelle pas `save`.
- `reserver` lit le trajet avec un **verrou** (`PESSIMISTIC_WRITE`) : deux usagers simultanés ne peuvent pas obtenir la même place.
