## `DB Diagram`
![alt](https://imgur.com/y7FrbUH.png)
![alt](https://imgur.com/y7FrbUH.png)

## `Users`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | PK, not null |
| username  | varchar(40) | not null, unique |
| email  | varchar(255) | not null, unique |
| hashed_password  | varchar(255) | not null, binary |
| profile_img_url| varchar(255) | |

## `Record_listings`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | PK, not null |
| seller_id  | integer  | not null, foreign key |
| review_id  | integer  | not null, foreign key |
| artist | varchar(100) | not null |
| album | varchar(100) | not null |
| artist | varchar(100) | not null |
| genres | varchar(100) | not null |
| description | text(255) | not null |
| condition | varchar(50) | not null |
| price | decimal | not null |
| num_copies_available | not null |
| created_at | timestamp | |
* `seller_id` references `users` table
* `review_id` references `reviews` table

## `Images`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | PK, not null |
| url | varchar(255) | not null |
| record_listing_id  | integer  | not null, foreign key |
| created_at | timestamp | |
* `record_listing_id` references `record_listings` table

## `Tracks`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | PK, not null |
| duration | decimal |  |
| record_listing_id  | integer  | not null, foreign key |
| created_at | timestamp | |
* `record_listing_id` references `record_listings` table

## `Orders`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | PK, not null |
| user_id  | integer  | not null, foreign key |
| created_at | timestamp | |
* `user_id` references `users` table

## `Order_items(join table)`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| order_id  | integer  | not null, foreign key |
| record_listing_id  | integer  | not null, foreign key |
* `order_id` references `orders` table
* `record_listing_id` references `record_listings` table

## `Reviews`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | PK, not null |
| review  | text(255)  | not null |
| user_id  | integer  | not null, foreign key |
| record_listing_id  | integer  | not null, foreign key |
| star_rating | decimal | |
|created_at | timestamp | |
* `user_id` references `users` table
* `record_listing_id` references `record_listings` table





