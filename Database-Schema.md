



***


# Main Feature Tables

## `Users`
Column Name | Data Type | Details
--------|--------|--------
`id` | int | primary key, not null
userName | string | not null, unique
email | string | not null, unique
hashedPassword | string | not null
createdAt | timestamp | not null
updatedAt | timestamp | not null

## `Groups`
Column Name | Data Type | Details
------|-------|---------------------
`id` | int | primary key, not null
name | text | not null
about | text | not null
calendar | calendar | not null
userId | int | not null, foreign key 
createdAt | timestamp | not null
updatedAt | timestamp| not null

* `userId` references `users` table

## `Memebers`
Column Name | Data Type | Details
--------|--------|--------
userId | int | not null, foreign key
groupId | int | not null, foreign key
createdAt | timestamp | not null
updatedAt | timestamp| not null

*`userId` references `users` table
*`groupId` references `group` table

## `Events`
Column Name | Data Type | Details
--------|--------|--------
`id` | int | primary key, not null
name | text | not null
details | text | not null
date | text | not null
location | text | not null
userId | int | not null, foreign key 
groupId | int | not null, foreign key
createdAt | timestamp | not null
updatedAt | timestamp| not null

*`userId` references `users` table
*`groupId` references `group` table
