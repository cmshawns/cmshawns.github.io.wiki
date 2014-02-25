## Why you should use Tiny.cc

I use [tiny.cc](http://tiny.cc) for my URL shortener whenever possible. Why? [Because](http://tiny.cc/help):

1. It's free - with all the same statistics, bookmarklet, etc. the other services offer.
2. **They allow you to edit the link destination, or even delete the short link entirely.**
3. They have an [open API](http://tiny.cc/api-docs).
4. You can create [QR Codes for your links](http://tiny.cc/qrcodes).

## Short dictionary URLs

### Using The Free Dictionary

Co-worker [@jonathanwindle](https://github.com/jonathanwindle) clued me in to [The Free Dictionary](http://www.thefreedictionary.com/)'s short URL:

`http://tfd.com/` _word_

So, linking to the definition of _colloquially_ looks like this:

`http://tfd.com/colloquially`

### Using DuckDuckGo (alternate)

To create a short URL for linking to a word's definition, use the [short URL](https://duck.co/help/company/short-domain) for [DuckDuckGo](https://duckduckgo.com/) and their [Bang](https://duckduckgo.com/bang.html) syntax together:

`http://ddg.gg/?q=` _word_ `+!di`

So, linking to the definition of _colloquially_ looks like this:

`http://ddg.gg/?q=colloquially+!di`

**Notes:**

- `https` doesn't work, but the link will redirect to `https://duckduckgo.com` before evaluating the rest.
- The bang specifier has to come after the `q=` portion of the query parameter.
- The Bang code above redirects to [Dictionary.com](http://dictionary.com), but others are available.