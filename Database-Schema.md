# `Schema`
## `Users`
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `username`        | string    | not null, unique, indexed      |
| `email`           | string    | not null, unique, indexed      |
| `session_token`   | string    | not null, unique, indexed      |
| `password_digest` | string    | not null                       |
| `website` | string |
| `bio` | string | limit: 150
| `display_name` | string | limit: 30
| `gender` | string |   
| `phone_number` | string | limit: 15                   
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `Posts`
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `user_id`         | integer   | not null, foreign key, indexed |
| `caption` | text | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `Post Likes`
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `liker_id`        | integer    | not null, foreign_key, indexed      |
| `post_id`        | integer    | not null, foreign_key, indexed      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
|`liker_id, post_id`| | unique, indexed |

## `Comments`
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `user_id`        | integer    | not null, foreign key, indexed      |
| `post_id`           | integer    | not null, foreign key, indexed      |
| `body` | text | not null
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `Comment Likes`
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `liker_id`        | integer    | not null, foreign_key, indexed      |
| `comment_id`        | integer    | not null, foreign_key, indexed      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
|`liker_id, comment_id` | | unique, indexed |

# `Associations`
## `Users`
| Association     | Primary Key | Foreign Key | Class Name
|-------------------|-----------|---------------|-----------------|
| `has_many :posts` | :id  | :user_id | :Image
| `has_many :post_likes` | :id | :user_id | :ImageLike
| `has_many :comments` | :id | :user_id | :Comment 
| `has_many :comment_likes` | :id | :user_id | :CommentLike 

## `Posts`
| Association     | Primary Key | Foreign Key | Class Name
|-------------------|-----------|---------------|-----------------|
| `belongs_to :user`   | :id   | :user_id | :User 
| `has_many :likes` | :id | :image_id | :Image 
| `has_many :comments` | :id | :image_id | :Comment 

## `Post Likes`
| Association     | Primary Key | Foreign Key | Class Name
|-------------------|-----------|---------------|-----------------|
| `belongs_to :user`   | :id   | :user_id | :User
| `belongs_to :post`   | :id   | :image_id | :Image

## `Comments`
| Association     | Primary Key | Foreign Key | Class Name
|-------------------|-----------|---------------|-----------------|
| `belongs_to :user`   | :id   | :user_id | :User
| `belongs_to :post`   | :id   | :image_id | :Image
| `has_many :likes` | :id | :comment_id | :Comment 

## `Comment Likes`
| Association     | Primary Key | Foreign Key | Class Name
|-------------------|-----------|---------------|-----------------|
| `belongs_to :user`   | :id   | :user_id | :User
| `belongs_to :comment`   | :id   | :comment_id | :Comment 