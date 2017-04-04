## /users
| Method | Requirement                   | Returns       |
|:-------|:------------------------------|:--------------|
| GET    | Admin role('user management') | List of users |

## /users/:username
| Method | Requirement                     | Returns |
|:-------|:--------------------------------|:--------|
| GET    | Logged in username == :username | A user  |
| PATCH  | Logged in username == :username | -       |
| DELETE | Logged in username == :username | -       |

## /users/:username/pokemons
GET  

## /users/:username/pokemons/:pokemonID
POST  