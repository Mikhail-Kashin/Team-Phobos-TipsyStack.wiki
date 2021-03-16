![final-schema](https://user-images.githubusercontent.com/73559203/111179443-5475d200-8569-11eb-93e2-b9d0d6e597fd.PNG)


***


# Main Feature Tables

## `users`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
userName | string | not null, unique
email | string | not null, unique
hashedPassword | string | not null
createdAt | timestamp | not null
updatedAt | timestamp | not null

## `cocktailQs`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
question | text | not null
userId | int | not null, foreign key 
createdAt | timestamp | not null
updatedAt | timestamp| not null

* `userId` references `users` table


## `cocktailAs`
Column Name | Data Type | Details
------|-------|---------------------
id | int | primary key, not null
answer | text | not null
userId | int | not null, foreign key
cocktailQId | int | not null, foreign key
createdAt | timestamp| not null
updatedAt | timestamp| not null 

* `userId` references `users` table
* cocktailQId references `cocktailQs` table

## `votes`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
voteDirection | boolean | not null
userId | int | not null, foreign key
cocktailAId | int | not null, foreign key
createdAt | timestamp| not null
updatedAt | timestamp| not null 

* `userId` references `users` table
* `cocktailAId` references `cocktailAs` table









 