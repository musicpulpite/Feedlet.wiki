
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

## `Feeds/Sources`

|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`user-id`        |integer    |not null, indexed        |
|`feed_name`      |string     |not null                 |
|`source_name`    |string     |not null                 |

index on `[feed_name, source], unique: true`<br/>

## `Articles`
 
|column name      |data type  |details                  |
|-----------------|-----------|-------------------------|
|`id`             |integer    |not null, primary key    |
|`source_name`    |string     |not null, indexed        |
|`source_url`     |string     |not null                 |
|`title`          |string     |not null                 |
|`author`         |string     |not null                 |
|`date_created`   |datetime   |not null                 |
|`snippet`        |text       |not null                 |
|`already_read`   |boolean    |not null                 |

index on `source_name`<br/>

