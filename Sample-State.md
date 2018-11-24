```javascript
{
  entities: {
    user: {
      id: 25,
      username: "news-junkie",
      feed_ids: [45, 46, 49, 53],
      source_list: ['ars-technica', 'espn', 'mashable']
    },
    feeds: {
      45: { feed_name: "Tech", source_ids: [2, 35, 79]},
      46: { feed_name: "Culture", sources_ids: [45, 184, 17]},
      49: { feed_name: "International Politics", source_ids: [29, 112, 150]},
      53: { feed_name: "Humor", sources_ids: [61, 143, 85}
    },
    sources: {
      2: { id: 2, source_name: "TechCrunch", source_image_url: "...",
        source_description: "Up-to-date news on all things tech", source_url: "www.techcrunch.com"}, 
      29: { id: 29, source_name: "The Economist", source_image_url: "...", 
        source_description: "Features and Op-eds on science and computing", source_url: "www.economist.com"},
      ...
    },
    articles: {
      48: { article_id: 48, source_id: 2,
      article_url: "www.techcrunch.com/2018/11/08/robyn-denholm-tesla-chair/", 
      title: "Tesla picks Telco Executive...", author: "Jon Russel",
      date_created: "Thursday, October 8, 2018 12:35:00"},
      ...
    }
  },
  ui: {
    modal: 'article-popup-page'
    optional_props: {article: {article_id: 48, source_id: 2,...}, saved: false, index: 5}
  },
  errors: {
    session: ["Incorrect username/password combination"],
    form: ["Invalid article reference"],
  },
  session: { currentUserId: 25 }
}
```