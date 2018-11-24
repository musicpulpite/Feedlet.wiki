
## `users`
|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`username`       |string     |not null, indexed, unique|
|`email`          |string     |not null, unique         |
|`password_digest`|string     |not null                 |
|`demo`           |boolean    |not null                 |
|`created_at`     |datetime   |not null                 |
|`updated_at`     |datetime   |not null                 |

index on `username, unique: true`<br/> 

## `sessions`
|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`user_id`        |integer    |not null, indexed        |
|`session_token`  |string     |not null, indexed, unique|

**N.B.** This joins table allows for multiple logins from different devices/ browsers<br/>
index on `user_id`<br/>
index on `session token, unique: true`

## `user_feeds`

|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`user_id`        |integer    |not null, indexed        |
|`feed_name`      |string     |not null, indexed        |


index on `[user_id, feed_name], unique: true`<br/>

## `feed_sources`

|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`feed_id`        |integer    |not null, indexed        |
|`source_id`      |integer    |not null, indexed        |

index on `[feed_id, source_id], unique: true`<br/>

## `news_sources` 

|column name         |data type  |details                  |
|--------------------|-----------|-------------------------|
|`id`                |integer    |not null, primary key    |
|`source_id`         |string     |not null, indexed        |
|`source_name`       |string     |not null, indexed        |
|`source_logo_url`   |string     |not null                 |
|`source_description`|text       |not null                 |
|`source_url`        |string     |not null                 |

index on `source_id, unique: true`<br/>
index on `source_name, unique: true`<br/>

## `articles`
 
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
index on `article_url, unique: true`

## `favorites`
 
|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`user_id`        |string     |not null, indexed        |
|`article_id`     |string     |not null, indexed        |

index on `[user_id, article_id], unique: true`

