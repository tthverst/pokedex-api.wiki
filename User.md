## User
| Field             | Type          | Default                      | Options  |
| ----------------- |:-------------:|:-----------------------------|:---------|
| [local](#local)   | Object        |                              |          |
| [google](#google) | Object        |                              |          |
| [github](#github) | Object        |                              |          |
| role              | String        | player                       | Required |
| pokemons          | [Number]      |                              |          |

## Local
| Field    | Type   | Options                     |
| -------- |:------:|:----------------------------|
| username | String | Required, Unique, Lowercase |
| password | String | Required                    |

## Google
| Field | Type   |
| ----- |:------:|
| id    | String |
| token | String |
| email | String |
| name  | String |

## Github
| Field    | Type   |
| -------- |:------:|
| id       | String |
| token    | String |
| username | String |
| name     | String |