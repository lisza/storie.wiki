Database schema

users
- username
- email (?)
- password_digest
- session_token
- biography
- image_url

`users`

| column name   | data type     | details  |
| ------------- |---------------| -----|
| `id`      | integer | not null, primary key |
| `username`      | string      | not null, indexed   |
| `password_digest` | string      | not null |
| `session_token` | string | not null, indexed, unique |
| `biography` | text |
| `image_url` | string |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

has_many :authored_stories
has_many :authored_comments
has_many :liked_stories
has_many :followers through: follows source: followers
has_many :following through: follows source: following

stories
- title
- description
- body
- author_id
- image_url

`stories`

| column name   | data type     | details  |
| ------------- |---------------| -----|
| `id`      | integer | not null, primary key |
| `title`      | string | not null |
| `body`      | text | not null |
| `author_id`      | string      | not null, indexed   |
| `created_at` | datetime | not null
| `updated_at` | datetime | not null


has_many :comments
has_many :likes
belongs_to :author

comments
- body
- author_id
- story_id

belongs_to :story
belongs_to :author

likes
- story_id
- author_id

belongs_to :story
belongs_to :author

follows
- following
- followers