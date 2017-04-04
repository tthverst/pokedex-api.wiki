## /pokemons
| Method | Requirement | Returns          |
|:-------|:------------|:-----------------|
| GET    | -           | List of pokemons |

## Filters
| Filter       | URL                           | Returns                                     |
|:-------------|:------------------------------|:--------------------------------------------|
| name         | /pokemons?filter=name         | List of pokemons with only the name         |
| types        | /pokemons?filter=types        | List of pokemons with only the types        |
| capture_rate | /pokemons?filter=capture_rate | List of pokemons with only the capture rate |
| heigth       | /pokemons?filter=heigth       | List of pokemons with only the heigth       |
| weigth       | /pokemons?filter=weigth       | List of pokemons with only the weigth       |

## /pokemons/:name
| Method | Requirement                   | Returns   |
|:-------|:------------------------------|:----------|
| GET    | -                             | A pokemon |
| DELETE | Admin role('delete pokemons') | A pokemon |