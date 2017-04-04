## /pokemons
| Method | Role needed | Returns          |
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
| Method | Role needed              | Returns   |
|:-------|:-------------------------|:----------|
| GET    | -                        | A pokemon |
| DELETE | Admin('delete pokemons') | A pokemon |