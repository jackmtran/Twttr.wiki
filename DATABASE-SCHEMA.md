##
![twitter](https://user-images.githubusercontent.com/99513086/182242195-a24b9442-d29e-4d01-aaa2-3a637f636236.png)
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

## Likes
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| tweetId        | integer   | not null, foreign key | 
| userId         | integer   | not null, foreign key |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              | 

## Retweets
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| tweetId        | integer   | not null, foreign key | 
| userId         | integer   | not null, foreign key |
| createdAt      | timestamp | not null              |
| updatedAt      | timestamp | not null              | 


