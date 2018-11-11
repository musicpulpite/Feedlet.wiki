# Frontend Routes

The basic structure of my frontend components will be: 
* `Root`<br/>
  *  `App`<br/>
     * `NavBar`
     * `SideBar`
     * (Main content Component)

The following routes, defined in `Sidebar` will render the components in the main content section<br/>

* `/welcome`

* `/my` (Today page)
  * `SourcesIndex`
    * `ArticleComponent`

* `/saved` (Read later tab)
  * `ArticlesIndex`
    * `ArticleComponent`

* `/latest` (All feeds)
  * `FeedsIndex`
    * `ArticleComponent`

* `/category/:feed_name` (Latest articles from feed)
  * `FeedsShow`
    * `ArticleComponent`

* `/subscription/:source_url` (Latest articles from particular source)
  * `SourcesShow`
    * `ArticleComponent`

* `/organize` (Edit feed sources)
  * `FeedsForm`
