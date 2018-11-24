# Frontend Routes

The basic structure of my frontend components will be: 
* `Root`<br/>
  *  `App`<br/>
     * `/welcome` or `/login` or `/signup`<br/>
      or
     * `NavBar`
     * `SideBar`
     * (Main content Component)

The following routes, defined in `Sidebar` will render the components in the main content section<br/>

* `/my` (Today page)
  * `TodayContentContainer`
    * `ArticlesPage`

* `/saved` (Read later tab)
  * `FavoriteArticlesContainer`
    * `ArticlesPage`

* `/latest` (All feeds)
  * `AllArticlesContainer`
    * `ArticlesPage`

* `/category/:feed_name` (Latest articles from feed)
  * `FeedArticlesContainer`
    * `ArticlesPage`

* `/subscription/:source_url` (Latest articles from particular source)
  * `SourceArticlesPage`
    * `ArticleComponent`

* `/discover` (Edit feed sources)
  * `SourcesPage`

* `/search/:searchQuery` (search results from all subscribed sources)
  * `SearchArticlesContainer`
    * `ArticlesPage`
