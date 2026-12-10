# tp-api-tmdb
TP Postman - API TMDB
# TP - Utilisation de l'API TMDB avec Postman

## Contenu
- `TP API TMDB.postman_collection.json` : export de la collection Postman (format v2.1)
- Documentation publiée : COLLE_TON_URL_ICI

## Configuration
- URL de base : `https://api.themoviedb.org/3`
- Authentification : Bearer Token (API Read Access Token TMDB) configuré au niveau de la collection, via la variable d'environnement `{{tmdb_token}}`.
- Le token n'est pas inclus dans ce dépôt pour des raisons de sécurité.

## Exercices
| Exercice | Endpoint utilisé |
|---|---|
| 1.1 - Recherche d'un film par titre | `GET /search/movie` |
| 1.2 - Recherche avec filtres multiples | `GET /discover/movie` |
| 2 - Détails d'un film | `GET /movie/{movie_id}` |
| 3 - Recherche d'un acteur | `GET /search/person` |
| 4 - Filmographie d'un acteur | `GET /person/{person_id}/movie_credits` |
| 5 - 30 films populaires | `GET /movie/popular` (pages 1 et 2) |
| 6 - Comparaison des notes | `GET /movie/{movie_id}` pour chaque film |
| 7 - Documentation | publiée avec Postman (lien ci-dessus) |

## Réponse à l'exercice 6
Les trois films de Leonardo DiCaprio les mieux notés sur TMDB parmi ceux étudiés : Inception (8.373), Django Unchained (8.194) et Shutter Island (8.194).
