### `users`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | string | not null, indexed |
| `email` | string | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* User's `email` is used only for logging in

___

### `servers`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `admin_id` | integer | indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `admin_id` references `users`
* `admin_id` presence: true indicates regular server
* `admin_id` presence: false indicates direct message server

___

### `channels`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null, indexed |
| `server_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `server_id` references `servers`
* index on `name, server_id, unique: true`

___

### `messages`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `body` | string | not null, indexed |
| `author_id` | integer | not null, indexed, foreign key |
| `channel_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `author_id` references `users`
* `channel_id` references `channels`

___

### roles
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `name` | string | not null |
| `server_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `server_id` references `servers`

___

### `memberships`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `server_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* `server_id` references `servers`

___

### `permissions`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `role_id` | integer | not null, indexed, foreign key |
| `channel_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `role_id` references `roles`
* `channel_id` references `channels`

___

### `user_roles`
| column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, indexed, foreign key |
| `role_id` | integer | not null, indexed, foreign key |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |
* `user_id` references `users`
* `role_id` references `roles`