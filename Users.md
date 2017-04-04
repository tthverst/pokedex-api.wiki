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
| Method | Requirement                     | Returns                   |
|:-------|:--------------------------------|:--------------------------|
| GET    | Logged in username == :username | A list of caught pokemons |

## /users/:username/pokemons/:pokemonID
| Method | Requirement                     | Returns                   |
|:-------|:--------------------------------|:--------------------------|
| POST   | Logged in username == :username | A list of caught pokemons |

## /users/app/:username/pokemons
| Method | Requirement | Header         | Returns                   |
|:-------|:------------|:---------------|:--------------------------|
| GET    | -           | x-access-token | A list of caught pokemons |

## /users/app/:username/pokemons/:pokemonID
| Method | Requirement | Header         | Returns                   |
|:-------|:------------|:---------------|:--------------------------|
| POST   | -           | x-access-token | A list of caught pokemons |

## /users/authenticate
| Method | Requirement        | Header         | Returns                   |
|:-------|:-------------------|:---------------|:--------------------------|
| POST   | username, password | x-access-token | A list of caught pokemons |