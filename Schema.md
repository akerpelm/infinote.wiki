## DB Schema

### `users`

| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id`| integer | not null, primary key |
| `email`| string| not null, indexed, unique |
| `username` | string | not null: false
| `password_digest`| string| not null |
| `session_token`| string| not null, indexed, unique |
| `created_at`| datetime| not null |
| `updated_at`| datetime| not null |

* index on `email, unique: true`
* index on `session_token, unique: true`
* N.B: username not required to register (`not null: false`), but user may have the option to add username post-login.
### `notes`

| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id`| integer | not null, primary key |
| `title`| string | indexed, unique |
| `content`| string | not null, indexed, unique |
| `author_id`| integer | not null, indexed, foreign key|
| `notebook_id` | integer | indexed, foreign key |
| `created_at`| datetime| not null |
| `updated_at`| datetime| not null |

* `author_id` references `users`
* `notebook_id` references `notebook`
* index on `title`
* index on `notebook_id`
* index on `author_id`

### `notebooks`

| column name | data type | details |
| ----------- | ----------- | ----------- |
| `id`| integer | not null, primary key |
| `title`| string | not null, indexed, unique |
| `author_id`| integer | not null, indexed, foreign key|
| `created_at`| datetime| not null |
| `updated_at`| datetime| not null |

* `author_id` references `users`
* index on `[:title, :author_id] , unique: true`
* note: no need to index `author_id`, as there will only ever be one `author_id`

### `tags`

|column name | data type | details |
| ---------- | --------- | --------- |
| `id` | integer | not null, primary key |
| `name` | string | not null, unique, indexed |
| `author_id` | string | not null, indexed, foreign key | 
| `created_at`| datetime| not null |
| `updated_at`| datetime| not null |

* `author_id` references `users`
* index on `author_id, unique: true`
* index on `name, unique: true`

### `tagged_notes`

|column name | data type | details |
| ---------- | --------- | --------- |
| `id` | integer | not null, primary key |
| `tag_id` | string | not null, unique, indexed, foreign key |
| `note_id` | string | not null, indexed, foreign key | 
| `created_at`| datetime| not null |
| `updated_at`| datetime| not null |
* `tag_id` references `tags`
* `note_id` references `notes`
* index on `[:note_id]`, unique: true
* index on `[:tag_id]`, unique: true 