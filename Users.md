## /users
| Method | Role needed              | Returns       |
|:-------|:-------------------------|:--------------|
| GET    | Admin('user management') | List of users |

## /users/:username
| Method | Role needed        | Returns |
|:-------|:-------------------|:--------|
| GET    | Admin('this user') | A user  |
| PATCH  | Admin('this user') | -       |
| DELETE | Admin('this user') | -       |

## /users/:username/pokemons
GET  

## /users/:username/pokemons/:pokemonID
POST  