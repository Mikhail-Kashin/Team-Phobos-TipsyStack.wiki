![3](https://user-images.githubusercontent.com/73559203/110150429-1ec83080-7d94-11eb-8e36-45a79d816132.PNG)


***


# Main Feature Tables

## `users`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
username | string | not null, unique
email | string | not null, unique
hashpassword | string | not null
created_at | timestamp | not null
updated_at | timestamp | not null

## `cocktailQs`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
question | text | not null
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
userId | int | not null, foreign key
cocktailQId | int | not null, foreign key
created_at | timestamp| not null
updated_at | timestamp| not null 

* `userId` references `users` table
* cocktailQId references `cocktailQs` table

## `votes`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
voteDirection | boolean | not null
userId | int | not null, foreign key
cocktailAId | int | not null, foreign key
created_at | timestamp| not null
updated_at | timestamp| not null 

* `userId` references `users` table
* `cocktailAId` references `cocktailAs` table

***

# Bonus Feature Tables

## `tagTypes`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
type | string | not null, unique
created_at | timestamp| not null
updated_at | timestamp| not null 

## `tags`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
tagTypesId| int | not null, foreign key
cocktailQId | int | not null, foreign key
created_at | timestamp| not null
updated_at | timestamp| not null 

* `tagTypesId` references `tagTypes` table
* `cocktailQId` references `cocktailQs` table

## `comments`
Column Name | Data Type | Details
------|-------|---------------------
id | int | primary key, not null
comment | text | not null
userId | int | not null, foreign key
cocktailQId | int | not null, foreign key
cocktailAId | int | not null, foreign key
created_at | timestamp| not null
updated_at | timestamp| not null 

* `userId` references `users` table
* `cocktailQId` references `cocktailQs` table
* `cocktailAId` references `cocktailAs` table







 