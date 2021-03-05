![TipsySchema2](https://user-images.githubusercontent.com/73559203/110143069-afe6d980-7d8b-11eb-8283-7bca042dad5b.PNG)


***


# Main Feature Tables

## `users`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
username | string | not null, unique
email | string | not null, unique
password | string | not null
created_at | timestamp | not null
updated_at | timestamp | not null

## `cocktailQs`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
question | text | not null
votes | int | 
userId | int | not null, foreign key 
*tagId | int | foreign key
created_at | timestamp | not null
updated_at | timestamp| not null

* `userId` references `users` table
* *`tagId` references `tags` table

## `cocktailAs`
Column Name | Data Type | Details
------|-------|---------------------
id | int | primary key, not null
answer | text | not null
votes | int | 
userId | int | not null, foreign key
cocktailQId | int | not null, foreign key
created_at | timestamp| not null
updated_at | timestamp| not null 

* `userId` references `users` table
* cocktailQId references `cocktailQs` table

*`tagsId` references a bonus table

***

# Bonus Feature Tables

## `tags`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
type | string | not null, unique
created_at | timestamp| not null
updated_at | timestamp| not null 

## `comments`
Column Name | Data Type | Details
------|-------|---------------------
id | int | primary key, not null
comment | text | not null
votes | int | 
userId | int | not null, foreign key
cocktailQId | int | not null, foreign key
cocktailAId | int | not null, foreign key
created_at | timestamp| not null
updated_at | timestamp| not null 

* `userId` references `users` table
* `cocktailQId` references `cocktailQs` table
* `cocktailAId` references `cocktailAs` table







 