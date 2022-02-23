## `DB Diagram`
![alt](https://imgur.com/jZUcBgq.png)


## `Users`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | PK, not null |
| username  | varchar(40) | not null, unique |
| email  | varchar(255) | not null, unique |
| hashed_password  | varchar(255) | not null, binary |
| profile_img_url| varchar(255) | |
| address | varchar(100) | not null |
| city | varchar(100) | not null |
| state | varchar(100) | |
| zip_code | varchar(100) | not null |
| country | varchar(100) | not null |
| created_at | timestamp | |

## `Record_listings`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | PK, not null |
| seller_id  | integer  | not null, foreign key |
| artist | varchar(100) | not null |
| album | varchar(100) | not null |
| genres | varchar(100) | not null |
| description | text(255) | not null |
| condition | varchar(50) | not null |
| price | decimal | not null |
| num_copies_available | integer | not null |
| created_at | timestamp | |
| img_url | varchar(255) | |
* `seller_id` references `users` table



## `Orders`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| id  | integer  | PK, not null |
| user_id  | integer  | not null, foreign key |
| created_at | timestamp | |
| total_cost | float | not null |
| delivery_instructions | varchar(100) | |
* `user_id` references `users` table

## `Order_items`
| Column Type  | Data Type | Details |
| ------------- | ------------- | ------------- |
| order_id  | integer  | not null, foreign key |
| record_listing_id  | integer  | not null, foreign key |
| num_items_ordered | integer | not null |
| created_at | timestamp | |
* `order_id` references `orders` table
* `record_listing_id` references `record_listings` table







