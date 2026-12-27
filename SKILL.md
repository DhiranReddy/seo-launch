---
name: seo-launch
description: Get a new or existing website found on Google, Bing and AI search, covering indexing, sitemap, Search Console, IndexNow, titles, link previews, content. Use for SEO, "nobody visits my site" or "not on Google".
---

# SEO launch

Help a site get found. Three questions, always in this order, because each depends on the one before:

1. **Can search engines reach it?** Fixed in code, in hours.
2. **Can they tell what each page is for?** Fixed in code and copy, in days.
3. **Is it the best answer to something people search for?** This is where traffic comes from. It takes months and is mostly not code.

Most launch checklists stop at the first question. Submitting a site makes it possible to appear. It does not make anyone search for it. Tell the user this early, so they do not wait for traffic that a sitemap cannot bring.

## Workflow

1. **Get the facts:** live address, who the site is for, what it wants visitors to do, countries and languages, and whether it is new or has lost traffic.
2. **Check the live site**, not only the code. What is deployed is what gets indexed.
3. **Audit** with the lists below. Record each item as done, missing, not applicable or unverified, with evidence.
4. **Fix the blockers first.** One wrong line can hide a whole site, and nothing else matters until it is gone.
5. **Hand over the account steps** the user has to do, with exact clicks.
6. **Agree what to publish**, and when to check results.

If traffic dropped suddenly, look for a cause before changing anything: a recent deploy, a moved address, a blocked page, a manual action in Search Console, or a known search update on that date. Search guidance changes often, so check official documentation before stating a rule about a feature.

## 1. Can they reach it?

**Blockers, check these first**
- No leftover `noindex` in the page or in the `X-Robots-Tag` header. Staging settings often go live by accident.
- `robots.txt` does not block pages that should rank, or the scripts and styles they need.
- Public pages return 200 without signing in. Missing pages return a real 404, not a friendly page with status 200.
- The main text and links are in the HTML the server sends. Google can run JavaScript, but later and less reliably, and many other crawlers do not.

```bash
curl -sI https://example.com | grep -iE "^HTTP|location|x-robots-tag"
curl -s https://example.com/robots.txt
curl -s https://example.com | grep -oiE '<title>[^<]*|<meta[^>]*(description|robots|og:)[^>]*>|<link[^>]*canonical[^>]*>|<h1[^>]*>[^<]*'
```

If the last command does not show the title, description and main heading, the page depends on JavaScript for them.

**Real links.** Search engines follow `<a href="/page">`. A button or a `div` that changes the page with a click handler is a dead end to them, and to people who open links in a new tab. This is common in generated apps. Run this in the browser console on each main page. It lists links with no usable address, and other things that act like links:

```js
[...document.querySelectorAll('a:not([href]), a[href="#"], a[href^="javascript:"], [role="link"]:not(a), [onclick]:not(a, button, input)')]
```

Handlers added by a framework do not show up there, so also search the code for `router.push`, `navigate(` and `onClick` on cards and menu items.

**The same page on a phone.** Google indexes the phone version. Text, links, headings, images and structured data that exist only on the desktop layout may not count. Making them smaller, or folding them into a section that is still in the HTML, is fine. Leaving them out is not. Do not load main content only after a tap or a swipe.

**One address per page**
- One version only: https, and either www or not. The others redirect permanently.
- A canonical link on each page, pointing to its own clean address. A shared layout that gives every page the homepage's canonical tells Google to ignore the rest.
- Preview and staging sites are kept out with a password or `noindex`.

**To keep a page out of search,** use `noindex` and let it be crawled. Blocking it in `robots.txt` as well stops crawlers from seeing the `noindex`. Neither one protects private data. Only a login does.

**Sitemap**
- Lists only public pages that return 200 and are meant to rank. Leave out login, reset and account pages.
- Generated from the real pages, so it never goes stale, with a true `lastmod`. Google ignores `priority` and `changefreq`.
- Linked from `robots.txt`.

## 2. Can they tell what it is for?

- **Title:** unique for each page, says what the page offers in the words people use, name of the site at the end. About 60 characters before it is cut.
- **Description:** unique, one or two honest sentences. It does not affect ranking, but it affects who clicks.
- **One main heading** that matches what the page is about. A slogan alone tells nobody what the product is, so put the plain description next to it.
- **Internal links** with descriptive words. Every page that matters is reachable by a normal link from another page.
- **Readable addresses:** `/trips/goa-weekend`, not `/p?id=83`. Redirect old ones when they change.
- **Images** have useful alt text and sensible file names.
- **Languages:** separate addresses with `hreflang` only for real translations.
- **Speed and mobile** work well. Good scores help a little between similar pages and will not rescue a weak one.

**Link previews.** Set `og:title`, `og:description`, `og:url`, `og:image` and `twitter:card`. The image is about 1200 x 630 px, at a full https address, and readable when small. These do not raise rankings. They decide whether a shared link gets clicked. Test by sending the link in a real chat, and remember that apps cache old previews.

**Structured data.** Add it only where it describes something visible on the page and a search feature uses it: Organization, Product, Article, Breadcrumb, Event, LocalBusiness, Recipe. Never mark up reviews or ratings that are not real and shown. Check with the Rich Results Test. FAQ results no longer appear in Google Search, as of May 2026, so do not add FAQ markup to win space.

## 3. Is it worth finding?

Ask what the site can answer better than what already ranks. Then:

1. **List ten real searches** from customers' questions, Search Console, autocomplete and forums. Do not invent search volumes. If no tool provides them, say they are unknown.
2. **Look at what ranks now** for each. If the first page is all large brands or all videos, choose a narrower search.
3. **Give each search one page** that fully answers it, with something others lack: first-hand experience, real data, photos, a tool, a price, a comparison that admits weaknesses.
4. **Start narrow.** "Weekend trip planner for a group of 6 from Bengaluru" is winnable. "Travel planner" is not, for a new site.
5. **Earn mentions** where the audience already is: directories that people use, communities, partners, a launch post, useful free tools. Never buy links, trade them in bulk or post fake reviews.

A new site is usually found first by people searching its name. Check that it ranks for that, and pick a name that is not already a common word or a known brand.

Pages made in bulk with only the city or keyword changed are treated as spam. Publish a page when it has something of its own to say.

**Text written with AI** is allowed, but a person who knows the subject must check it before it goes live. Google's guidance has called this critical since October 2026, and it covers titles, descriptions and alt text too. For each page, check names, numbers, dates, prices, quotes and links against a source, remove what cannot be confirmed, and add something the model could not know. Claude can list the claims and find sources, but it should not sign off its own text.

**AI search.** Google says no special files or markup are needed for its AI features, so `llms.txt` and rewriting pages "for AI" are not worth the time there. What helps is the same work: pages that can be crawled, clear answers, original information and accurate facts about who is behind the site. Decide on purpose whether AI crawlers may read the site, and check that `robots.txt` and the firewall match the decision.

## Account steps for the user

Give these as short numbered steps. The user signs in and does them.

1. **Google Search Console:** add the site as a Domain property, verify with the DNS record, submit the sitemap, then inspect the homepage and request indexing.
2. **Bing Webmaster Tools:** import from Search Console. It takes a minute, and Bing's index is also used by some other search and AI products.
3. **IndexNow:** tells Bing and some other engines about new and changed pages. Google does not take part. Worth it for sites that publish or change often. Many hosts and plugins have it built in.
4. **Google Business Profile:** only for a business with a real location or service area. Search for the business on Google Maps first. If a profile exists already, claim it instead of making a second one.

For IndexNow, host a text file named after the key at the root of the site, then send changed addresses when they are published:

```bash
curl -X POST https://api.indexnow.org/indexnow -H "Content-Type: application/json" \
  -d '{"host":"example.com","key":"YOUR_KEY","urlList":["https://example.com/new-page"]}'
```

The key is public by design. Send only pages that really changed.

## What to expect

- Indexing takes from a few days to several weeks, and Google does not index everything.
- Useful movement for a new site usually takes three to six months.
- Watch Search Console weekly at most: pages indexed, searches that show the site, clicks. Impressions rising before clicks is a good sign.
- Until search works, people come from places the owner goes to in person. Suggest two that fit.

Never promise a position, a date or an amount of traffic.

## Report

- **Verdict** for each of the three questions, in one line each
- **Blocking now:** item, evidence, fix
- **Fixed**
- **Your steps:** the account tasks still to do
- **Next three pages to publish**, and the search each one answers
- **Not verified**, such as indexing status without Search Console access
