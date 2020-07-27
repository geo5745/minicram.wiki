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

## Cards:
column_name | data_type | details
---|---|---
id | integer | not null, pk
question_text | string | not null
set_id | integer | not null, fk
created_at | datetime | not null
updated_at | datetime | not null
* association with answers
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

## Answers:
column_name | data_type | details
---|---|---
id | integer | not null, pk
answer_text | string | not null
correct_answer | boolean | not null 
card_id | integer | not null, fk
created_at | datetime | not null
updated_at | datetime | not null

## Images:
column_name | data_type | details
---|---|---
id | integer | not null, pk
file_name | string |
file_path | string |
card_id | integer | not null, fk
answer_id | integer | not null, fk
created_at | datetime | not null
updated_at | datetime | not null

## Sets: 
column_name | data_type | details
---|---|---
id | integer | not null, pk
title | string | not null
created_at | datetime | not null
updated_at | datetime | not null
* index on title
* association with cards
* needs to have destroy dependents on cards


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