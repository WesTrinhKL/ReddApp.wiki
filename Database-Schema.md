# `DATABASE SCHEMA`
***
## Users 
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| username | string |  not null, unique|
| hashedPassword | string |  not null, unique|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

***
## Posts
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| content | string |  not null|
| userId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`userId `references `Users` table

***
## Likes
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| postId | integer |  not null, FK|
| userId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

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
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`userId `references `Users` table
*`postId`references `Posts` table

***
## Follow
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| following (belongs to) | integer |  not null, FK|
| follower | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|
