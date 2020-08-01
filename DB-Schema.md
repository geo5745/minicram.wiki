## Users:
column_name | data_type | details
---|---|---
id | integer | not null, pk
username | string | not null, unique
email | string | not null
birthday | date | not null
session_token | string | not null
password_digest | string | not null
created_at | datetime | not null
updated_at | datetime | not null
* index on username
* index on email

## Sets: 
column_name | data_type | details
---|---|---
id | integer | not null, pk
title | string | 
description | string | 
user_id | integer | not null, fk
created_at | datetime | not null
updated_at | datetime | not null

* index on title
* index on user_id
* user_id is the user who created the set
* association with cards - has many
* needs to have destroy dependents on cards


## Cards:
column_name | data_type | details
---|---|---
id | integer | not null, pk
term | string | 
definition | string |
set_id | integer | not null, fk
created_at | datetime | not null
updated_at | datetime | not null
* belongs to sets
* needs to have destroy dependents for answers

## Tags:
column_name | data_type | details
---|---|---
id | integer | not null, pk
label | string | not null
taggable_id | integer | not null, fk
taggable_type | string | not null
created_at | datetime | not null
updated_at | datetime | not null
* index on tag
* polymorphic association


## User Set Table:
_(keeps track of user's performance w/ each set)_
column_name | data_type | details
---|---|---
id | integer | not null, pk
set_id | integer | not null, fk
user_id | integer | not null, fk
card_id | integer | not null, fk
attempted | boolean | not null
correct | boolean | 
created_at | datetime | not null
updated_at | datetime | not null