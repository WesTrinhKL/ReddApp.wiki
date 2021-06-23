# `DATABASE SCHEMA`
***
## Users 
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| username | string |  not null, unique|
| hashedPassword | string |  not null, unique|
| otherUserID| string |  not null, FK|
| created_at| datetime| not null|
| updated_at| datetime| not null|

***
## Posts
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| content | string |  not null|
| userId | integer |  not null, FK|
| created_at| datetime| not null|
| updated_at| datetime| not null|

*`userId `references `Users` table

***
## Likes
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| postId | integer |  not null, FK|
| userId | integer |  not null, FK|
| created_at| datetime| not null|
| updated_at| datetime| not null|

*`userId `references `Users` table
*`postId`references `Posts` table

***
## Comment
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| content | string|  not null |
| userId | integer |  not null, FK|
| postId | integer |  not null, FK|
| created_at| datetime| not null|
| updated_at| datetime| not null|

*`userId `references `Users` table
*`postId`references `Posts` table