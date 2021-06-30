# `DATABASE SCHEMA`
***
## User
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| username | string |  not null, unique|
| hashedPassword | string |  not null, unique|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

***
## Post
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| content | string |  not null|
| userId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`userId `references `Users` table

***
## Like
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| liked | boolean |  not null |
| postId | integer |  not null, FK|
| userId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

* `userId `references `Users` table
* `postId`references `Posts` table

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

* `userId `references `Users` table
* `postId`references `Posts` table

***
## Follow
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| followingUserID (belongs to) | integer |  not null, FK|
| followerUserID | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

* `followingUserID `references `Users` table
* `followerUserID ` references `Users` table
