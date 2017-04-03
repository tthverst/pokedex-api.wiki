## Pokemon
| Field           | Type          | Options                     |
| --------------- |:-------------:| :-------------------------- |
| id              | Number        | Required, Unique            |
| name            | String        | Required, Unique, Lowercase |
| height          | Number        | Required                    |
| weight          | Number        | Required                    |
| types           | [String]      | Required, Unique            |
| [stats](#Stats) | Object        |                             |
| capture_rate    | Number        |                             |
| flavour_text    | String        |                             |


























## Stats
| Field           | Type          | Options                     |
| --------------- |:-------------:| :-------------------------- |
| hp              | Number        | Required                    |
| attack          | Number        | Required                    |
| defense         | Number        | Required                    |
| special-attack  | Number        | Required                    |
| special-defense | Number        | Required                    |
| speed           | Number        | Required                    |