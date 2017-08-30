Write it in ``config.toml`` in the root directory of the Hugo site.

```
baseurl = "Your Site URL"
languageCode = "ja"
title = "Your Site Name"
copyright = "(c) 2017 Your Site Name"
canonifyurls = true
paginate = 3

googleAnalytics = "Yout Google Analytics ID"

[params]
  description = "Your Site Description"
  author = "Your Name"

[taxonomies]
  category = "categories"
  tag = "tags"


[[menu.global]]
    name = "Category A"
    url = "/categories/Category-A-Link/"

[[menu.footer]]
    name = "About"
    url = "/page/about/"
```