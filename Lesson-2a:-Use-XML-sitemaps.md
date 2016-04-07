Use XML-sitemaps to inform search engines about pages available for crawling.

**Why?**

XML-sitemaps are an easy way to inform search engines about pages / data you want to be crawled. An XML-sitemaps lists URLS and additional metadata about each URL. 

**Intended outcome**

Short indexation period, and periodically re-crawled (indexation frequency).

**Possible approach**

1. Create an XML-sitemap for each URL (`<uri>` » `<loc>`) you want to be crawled.
2. Add additional metadata to each URL:

- `<lastmod>`: denotes when the data is last updated here. (for spatial data, put the date it is collected / measured).
- `<changefreq>`: denotes how often is the data updated.
- `<priority>`: priority related to other URL's in the sitemap

Example:<br />
    `<?xml version="1.0" encoding="UTF-8"?>`<br />
       `   <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">`<br />
          `      <url>`<br />
             `         <loc>https://geo4web.apiwise.nl/gemeente/GM0307</loc>`<br />
             `         <lastmod>2016-01-01</lastmod>`<br />
             `         <changefreq>yearly</changefreq>`<br />
             `         <priority>0.8</priority>`<br />
          `      </url>`<br />
       `   </urlset>`<br />


`<?xml version="1.0" encoding="UTF-8"?>`
   `<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">`
      `<url>`
         `<loc>https://geo4web.apiwise.nl/gemeente/GM0307</loc>`
         `<lastmod>2016-01-01</lastmod>`
         `<changefreq>yearly</changefreq>`
         `<priority>0.8</priority>`
      `</url>`
   `</urlset> `  

See also: [sitemaps.org](http://www.sitemaps.org/protocol.html)

However, XML-Sitemaps can be come very large for large (spatial) datasets.

<iframe src="www.geonovum.nl" width="200" height="200"></iframe>

**How to test**

**Evidence**
