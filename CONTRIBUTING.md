# Contribution Guidelines

## Suggest a feed

Check the table for duplicates, then [open a feed suggestion issue](https://github.com/muchdogesec/awesome_threat_intel_blogs/issues/new?template=suggest-a-feed.yml). Submit one issue per feed. The form asks for four fields.

- Blog name
- Source category (Analyst, Community, Government, Media, or Vendor)
- Publisher blog URL, scoped to the relevant section where applicable
- Publisher RSS or Atom URL, or a sitemap URL for that section

Maintainers complete the remaining metadata in the [master sheet](https://docs.google.com/spreadsheets/d/11ebsrFeCaoSup9V3n01tGw4h8vmlVhyQz0kn2EVHM-M/edit?gid=0#gid=0) and update the public table when merging an accepted feed. The table is sorted alphabetically by source category, then by blog name, ignoring case for both.

## Miscellaneous

### Finding feed URLs

Many feeds paths can be guessed when a standard blog framework is used. e.g by appending the following to the URL path;

* `/feed`
* `/rss`

Typically, but not always, feed URLs are also reported in the source code of the blog;

Right-click -> View Page Source -> Ctrl+f `atom` or `rss`

In some cases, blog categories have their own feeds so don't forget to check these if you only want a certain category of posts.

### Dealing with blogs with no feeds

There are a ton of security blogs that don't offer RSS or ATOM feeds. I understand why (namely, concerns over copywrite), but don't necessarily agree with the reasons why.

Why?

There are tons of services that will create feeds from websites, Google; "create rss feed for a website".

For example; https://rss.app/, https://fetchrss.com/, are just a few examples.

I can't recommend any, but on cursory testing they appear to pretty good at creating live feeds for blogs and Twitter feeds.
