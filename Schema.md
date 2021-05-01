## DB Schema

### `users`

| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id`| integer | not null, primary key |
| `email`| string| not null, indexed, unique |
| `password_digest`| string| not null |
| `session_token`| string| not null, indexed, unique |
| `created_at`| datetime| not null |
| `updated_at`| datetime| not null |

* index on `email, unique: true`
* index on `session_token, unique: true`

### `notes`

| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id`| integer | not null, primary key |
| `title`| string | not null, indexed, unique |
| `content`| string | not null, indexed, unique |
| `author_id`| integer | not null, indexed, foreign key|
| `notebook_id` | integer | indexed, foreign key |
| `created_at`| datetime| not null |
| `updated_at`| datetime| not null |

* `author_id` references `user`
* `notebook_id` references `notebook`


### `notebook`

| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id`| integer | not null, primary key |
| `title`| string | not null, indexed, unique |
| `author_id`| integer | not null, indexed, foreign key|
| `created_at`| datetime| not null |
| `updated_at`| datetime| not null |

