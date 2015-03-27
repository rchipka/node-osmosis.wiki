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

HTTP requests are automatically deferred by Osmosis' internal request queue. Requests that occur further down the command chain will be loaded first. The last-in first-out nature of the built-in request queue ensures that data is collected as quickly and efficiently as possible. For example, Osmosis will follow all of the result links on a search result page before continuing on to the next search result page.