## `DB Diagram`
![alt](https://imgur.com/anD5Rxl.png)

## `Users`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | PK, not null |
| username  | varchar(40) | not null, unique |
| email  | varchar(255) | not null, unique |
| hashed_password  | varchar(255) | not null, binary |
| profile_img_url| varchar(255) | |




