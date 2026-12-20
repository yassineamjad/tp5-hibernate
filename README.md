# TP 5 : Requêtes avancées avec JPA - Salles disponibles, recherche multi-critères et pagination

| Lab | Validation locale |
| --- | --- |
| Relations des entités | `mvn -Dtest=ReservationTest#modelsRelationsAndDeletesOrphan test` |
| Héritage JPA | `mvn -Dtest=InheritanceTest test` |
| Disponibilité, critères et pagination | `mvn -Dtest=ReservationTest#checksAvailabilityCriteriaAndPaginationAfterMigration test` |
| Verrou optimiste | `mvn -Dtest=ReservationTest#detectsStaleUpdateAndUsesFreshStateOnRetry test` |
| Cache L2 et N+1 | `mvn -Dtest=CacheDemoTest test` |
| Capstone réservation | `mvn test` puis `mvn compile exec:java` |

La démonstration applique la migration SQL à une base H2, crée 35 salles et affiche les temps et le nombre de requêtes pour la disponibilité et la pagination. Les réservations enregistrent leur version. La création d’une réservation acquiert un verrou sur la ligne de la salle pendant la vérification du créneau. Les créneaux consécutifs sont autorisés.
