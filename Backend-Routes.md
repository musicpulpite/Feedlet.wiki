# Backend Routes

## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `Post /api/users` - sign up 

### `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `feeds`
* `GET /api/user_feeds` - retrieve all of a user's feeds along with their associated sources
* `GET /api/user_feeds/:id` - retrieve all sources for a particular feed
* `POST /api/user_feeds` - create a new feed
* `DELETE /api/user_feeds/:id` - destroy a particular feed (and all of its dependent source associations)

### `feed_sources`
* `POST /api/feed_sources` - add a source to one of a user's feeds
* `DELETE /api/feed_sources` - remove a source from one of a user's feeds

### `sources`
* `GET /api/sources` - retrieve basic information/descriptions for all sources hosted on Feedlet
* `GET /api/sources/:id` - retrieve basic information for one source

### `articles`
* `GET /api/articles` - retrieve all "read later" articles for a particular user
* `POST /api/articles` - add "read later" article meta-data to the data table
* `DELETE /api/articles` - remove an article from "read later"

### `favorites`
* `GET /api/article_reads` - retrieve all "read later" articles for a particular user
* `POST /api/article_reads` - add a new favorite association and save the favorited article to the database if not already done so