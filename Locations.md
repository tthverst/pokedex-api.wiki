## /locations
| Method | Requirement                       | Returns           |
|:-------|:----------------------------------|:------------------|
| GET    | Admin role('location management') | List of locations |
| POST   | Admin role('location management') | -                 |
## /locations/:locationID
| Method | Requirement                       | Returns    |
|:-------|:----------------------------------|:-----------|
| GET    | Admin role('location management') | A location |
| PATCH  | Admin role('location management') | -          |
| DELETE | Admin role('location management') | -          |  
## /locations/:locationID/pokemon
| Method | Requirement                       | Returns                      |
|:-------|:----------------------------------|:-----------------------------|
| GET    | Admin role('location management') | The pokemon at this location | 