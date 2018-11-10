
## `Users`
|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`username`       |string     |not null, indexed, unique|
|`email`          |string     |not null, unique         |
|`password_digest`|string     |not null                 |
|`created_at`     |datetime   |not null                 |
|`updated_at`     |datetime   |not null                 |

index on `username, unique: true`<br/> 
index on `session token, unique: true`

## `Sessions`
|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`user_id`        |integer    |not null, indexed        |
|`session_token`  |string     |not null, indexed, unique|

**N.B.** This joins table allows for multiple logins from different devices/ browsers<br/>
index on `user_id`<br/>
index on `session token, unique: true`

## `User Feeds`

|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`user_id`        |integer    |not null, indexed        |
|`feed_name`      |string     |not null, indexed        |


index on `[user_id, feed_name], unique: true`<br/>

## `Feed Sources`

|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`feed_id`        |integer    |not null, indexed        |
|`source_id`      |integer    |not null, indexed        |

index on `[feed_id, source_id], unique: true`<br/>

## `Sources` 

|column name         |data type  |details                  |
|--------------------|-----------|-------------------------|
|`id`                |integer    |not null, primary key    |
|`source_name`       |string     |not null, indexed        |
|`source_logo_url'   |string     |not null                 |
|`source_description'|text       |not null                 |
|`source_url`        |string     |not null                 |

## `Articles`
 
|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`source_id`      |integer    |not null, indexed        |
|`article_url`    |string     |not null                 |
|`title`          |string     |not null                 |
|`author`         |string     |not null                 |
|`date_created`   |datetime   |not null                 |
|`content`        |text       |not null                 |

index on `source_name`<br/>

## `Reads`
 
|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`user_id`        |string     |not null, indexed        |
|`article_id`     |string     |not null, indexed        |

index on `[user_id, article_id], unique: true`

