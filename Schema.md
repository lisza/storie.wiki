# Database schema

Do I want an email for users?

## `users`

| column name       | data type     | details  |
| ------------------|---------------| ---------|
| `id`              | integer       | not null, primary key
| `username`        | string        | not null, indexed
| `biography`       | text          |
| `image_url`       | string        |
| `password_digest` | string        | not null
| `session_token`   | string        | not null, indexed, unique
| `created_at`      | datetime      | not null
| `updated_at`      | datetime      | not null

- has_many :authored_stories
- has_many :authored_comments
- has_many :liked_stories
(probs not necessary if we get the num_likes within the story detail, or maybe even store in my state: liked_by_current_user: true/false, to toggle likes more easily?)
- has_many :followers through: follows source: followers
- has_many :following through: follows source: following

## `stories`

| column name   | data type     | details  |
| ------------- |---------------| ---------|
| `id`          | integer       | not null, primary key
| `title`       | string        | not null
| `body`        | text          | not null
| `author_id`   | integer       | not null, indexed
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

- has_many :comments
- has_many :likes
- belongs_to :author

## `comments`

| column name   | data type     | details  |
| ------------- |---------------| ---------|
| `id`          | integer       | not null, primary key
| `body`        | text          | not null
| `story_id`    | integer       | not null, indexed
| `author_id`   | integer       | not null, indexed
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

- belongs_to :story
- belongs_to :author

## `likes`

| column name   | data type     | details  |
| ------------- |---------------| ---------|
| `id`          | integer       | not null, primary key
| `story_id`    | integer       | not null, indexed
| `author_id`   | integer       | not null, indexed
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null

- belongs_to :story
- belongs_to :author

## `follows`

| column name   | data type     | details  |
| ------------- |---------------| ---------|
| `id`          | integer       | not null, primary key
| `follower_id` | integer       | not null, indexed
| `following_id`| integer       | not null, indexed
| `created_at`  | datetime      | not null
| `updated_at`  | datetime      | not null