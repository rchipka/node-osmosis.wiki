# The command chain

The first commands usually issued are `config`, `get`, `post`, or `parse`.

Use `config` to configure global options

```javascript
osmosis.config({http:{concurrency:3}});
```

Use `parse` to parse an HTML or XML string

```javascript
osmosis.parse(html);
```

Use `get` or `post` to send an HTTP Request

```javascript
osmosis.get('http://google.com/search?q=parser', { page: 4 }, { proxy: 'http://localhost:1080' });
```

# HTTP Requests

### What gets requested first?

HTTP requests are automatically deferred by Osmosis' internal request queue. Requests that occur further down the command chain will be loaded first. The last-in first-out nature of the built-in request queue ensures that data is collected as quickly and efficiently as possible.

Instead of using timing functions to throttle or delay low-priority HTTP requests, Osmosis only makes HTTP requests when it's ready to (`http.concurrency` option). At the exact moment that there are no more high priority HTTP requests in the queue, Osmosis will immediately make the next low priority request.

###Example

For example, Osmosis will follow all of the result links on a search result page before continuing on to the next page.

**Simple example:**
Request `example.com/results`, follow each `a.result` link, then continue to the next page via `a.nextPage` and repeat.

```javascript
osmosis
.get('example.com/results')
.follow('a.result', { next: 'a.nextPage' })
// follow has high priority, next has low priority
```

**Advanced example:**
Send a POST request to `example.com/results` with `query` and `page` parameters. Follow each result link (`a.result`).

```javascript
var query = "cars";

osmosis
.post('example.com/results', { query: query, page: 1 })

// this request has high priority
.follow('a.result', {
    next: function(resultsPage, data, next) {
        var page = resultsPage.get('select.pages option:selected').content();
        this.request('post', 'example.com/results', { query: query, page: page+1 }, next);
        // this request has low priority
    }
})
```

Note that in this example `next` option provides callback function rather than a CSS selector. The first thing that the function does is search the `resultsPage` context for a `<select>` element. The currently select `<option>` tells us what page we're on. `resultsPage.get()` gives us the first element it could find with that selector, then we call `.content()` on that element to get the contents. We then send a POST request for the next page.

Also, note that instead of a callback function for `this.request`, we simply pass the `next` function that`s already provided. This is equivalent to:

```javascript
...
next: function(currentPage, data, next) {
    this.request('post', url, { page: page+1 }, function(err, nextPage) {
        next(nextPage, data);
    })
}
...
```