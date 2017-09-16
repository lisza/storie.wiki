Database schema

users
- username
- email (?)
- password_digest
- session_token
- biography
- image_url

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