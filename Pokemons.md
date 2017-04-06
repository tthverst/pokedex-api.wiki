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

## Querying
| Filter       | URL                           | Returns                                        |
|:-------------|:------------------------------|:-----------------------------------------------|
| type         | /pokemons?type=grass          | List of pokemons with only type grass          |
| capture_rate | /pokemons?capture_rate=7      | List of pokemons with only a capture rate of 7 |
| page         | /pokemons?page=2              | List of pokemons from page 2 (default page 1)  |
| limit        | /pokemons?limit=5             | List of 5 pokemons (default 10 pokemons)       |

## /pokemons/:name
| Method | Requirement                   | Returns   |
|:-------|:------------------------------|:----------|
| GET    | -                             | A pokemon |
| DELETE | Admin role('delete pokemons') | A pokemon |