
## `Users`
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

## `Feeds`

|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`user-id`        |integer    |not null, indexed        |
|`feed_name`      |string     |not null                 |
|`source_id`      |integer    |not null                 |

index on `[feed_name, source], unique: true`<br/>
**N.B.** Feeds are topical collections of news sources created and named by the user. Therefore, there may be several rows with the same **user_id** and **feed_name** but different **source_id**'s listing all of the sources that one particular user put in one of his/her feeds.

## `Sources` 

|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`source_name`    |string     |not null                 |
|`source_url`     |string     |not null                 |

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

