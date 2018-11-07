# Users
|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`username`       |string     |not null, indexed        |
|`email`          |string     |not null, indexed, unique|
|`password_digest`|string     |not null                 |
|`session_token`  |string     |not null                 |
|`created_at`     |datetime   |not null                 |
|`updated_at`     |datetime   |not null                 |

index on `username, unique: true`<br/> 
index on `session token, unique: true`

#Feeds/Sources

|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`user-id`        |integer    |not null                 |
|`feed_name`      |string     |not null, indexed        |
|`source`         |string     |not null, indexed        |


