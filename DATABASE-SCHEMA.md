##
![twitter1](https://user-images.githubusercontent.com/99513086/182242733-71fd5e12-0040-43c1-ba80-133bd8046a1f.png)
png)
----------------------------------------------------------------------------------------------------------------
 Users
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| username       | varchar   | not null, unique      | 
| email          | varchar   | not null, unique      |  
| bio            | varchar   | not null              | 
| profpic        | varchar   | not null              | 
| hashedPassword | varchar   | not null              | 
| createdAt      | timestamp | not null              | 
| updatedAt      | timestamp | not null              | 


## Tweets
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| content        | varchar   | not null              | 
| imageURL       | varchar   |                       |
| userId         | integer   | not null, foreign key | 
| likes          | integer   | not null, foreign key | 
| retweets       | integer   | not null, foreign key | 
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |


## Comments
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| userId         | integer   | not null, foreign key | 
| tweetId        | integer   | not null, foreign key | 
| comment        | varchar   | not null              |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              |



