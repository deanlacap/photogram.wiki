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
| `image_url` | string    |
| `gender` | string |   
| `phone_number` | string | limit: 12                    
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `Images`
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `user_id`         | integer   | not null, foreign key, indexed |
| `caption` | text | 
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `Image Likes`
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `user_id`        | integer    | not null, foreign_key, indexed      |
| `image_id`        | integer    | not null, foreign_key, indexed      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `Comments`
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `user_id`        | integer    | not null, foreign key, indexed      |
| `image_id`           | integer    | not null, foreign key, indexed      |
| `body` | text | not null
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `Comment Likes`
| Column            | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `user_id`        | integer    | not null, foreign_key, indexed      |
| `comment_id`        | integer    | not null, foreign_key, indexed      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

# `Associations`
## `Users`
| Association     | Primary Key | Foreign Key | Class Name
|-------------------|-----------|---------------|-----------------|
| `has_many :images` | :id  | :user_id | :Image
| `has_many :image_likes` | :id | :user_id | :ImageLike
| `has_many :comments` | :id | :user_id | :Comment 
| `has_many :comment_likes` | :id | :user_id | :CommentLike 

## `Images`
| Association     | Primary Key | Foreign Key | Class Name
|-------------------|-----------|---------------|-----------------|
| `belongs_to :user`   | :id   | :user_id | :User 
| `has_many :likes` | :id | :image_id | :Image 
| `has_many :comments` | :id | :image_id | :Comment 

## `Images Likes`
| Association     | Primary Key | Foreign Key | Class Name
|-------------------|-----------|---------------|-----------------|
| `belongs_to :user`   | :id   | :user_id | :User
| `belongs_to :image`   | :id   | :image_id | :Image

## `Comments`
| Association     | Primary Key | Foreign Key | Class Name
|-------------------|-----------|---------------|-----------------|
| `belongs_to :user`   | :id   | :user_id | :User
| `belongs_to :image`   | :id   | :image_id | :Image
| `has_many :likes` | :id | :comment_id | :Comment 

## `Comment Likes`
| Association     | Primary Key | Foreign Key | Class Name
|-------------------|-----------|---------------|-----------------|
| `belongs_to :user`   | :id   | :user_id | :User
| `belongs_to :comment`   | :id   | :comment_id | :Comment 