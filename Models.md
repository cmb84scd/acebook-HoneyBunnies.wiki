# Users 
## Relationships:
User has many posts
## Attributes
- id (auto)
- created_at (auto)
- profile_picture
- name
- email
- username
- password

# Posts
## Relationships:
Post has one User
## Attributes
- id (auto)
- created_at (auto)
- user_id
- content
- likes

# Likes
## Relationships:
Like has one User
Like has one Post
## Attributes
- id (auto)
- created_at (auto)
- user_id
- post_id

