# The command chain

Osmosis works by passing a context object and a data object down a command chain.

#####[context]
The context object is an XML/HTML [Document](https://github.com/polotek/libxmljs/wiki/Document) or [Element]
(https://github.com/polotek/libxmljs/wiki/Element).

#####[data]
The data object is just a regular object that starts out empty.

**The basic idea:**

```javascript
osmosis
.command1() // passes a context to command2
.command2() // receives context and inherits all data values
...

osmosis
.command3() // new instance doesn't receive context or data
```

####Contexts that might be passed

#####New context

Some commands select new elements or request new documents. These commands will pass a new context down the chain. For example `osmosis.find` will pass found elements to the next command.

#####Multiple contexts

A command can have more than one context (i.e. element) for the next command to process. Rather than pass an array of elements to the next command, it simply calls the command once for each element.

#####Same context

Other commands, such as `log` and `set` do passive operations. They simply forward the current context.

##The first command

The first commands usually issued are `config`, `get`, `post`, or `parse`.

Use `config` to configure global options

```javascript
// set a single value
osmosis.config('concurrency', 3);

// set a multiple values
osmosis.config({
    tries: 3,
    timeout: 30 *1000,
    proxy: 'http://localhost:1080',
});
```

Use `parse` to parse an HTML or XML string

```javascript
osmosis.parse(html);
```

Use `get` or `post` to send an HTTP Request

```javascript
osmosis.get('http://google.com/search?q=parser', { page: 4 }, { proxy: 'http://localhost:1080' });
```

After `get`, `post`, or `parse` has been called, it will pass the new context down the chain.

##Find some elements

`osmosis.find` will find elements based on a CSS or XPath selector and pass them down the chain.

#####Example
Find each `<div class="result">`

```javascript
osmosis
...
.find('div.result')
```

##Follow a link

##Set values

##Do anything

`osmosis.then` gives you all the power of an osmosis command. To use it, just give it a callback function with 3 arguments: context, data, next. Context is the current context at that point in the command chain. If the previous command was `get`, `post`, `follow`, or `parse` then the context will be a Document. If the previous command was `find` then the current context will be one of the Elements that was found.

##Logging

Osmosis has 3 different logging commands: `log`, `error`, and `debug`. Each of these takes a callback function with just one argument: the message being logged. 

####osmosis.log



# HTTP Requests

### What gets requested first?

HTTP requests are automatically deferred by Osmosis' internal request queue. Requests that occur further down the command chain will be loaded first. The last-in first-out nature of the built-in request queue ensures that data is collected as quickly and efficiently as possible.

Instead of using timing functions to throttle or delay low-priority HTTP requests, Osmosis only makes HTTP requests when it's ready to (`http.concurrency` option). When there are no more high priority HTTP requests in the queue, Osmosis will immediately make the next low priority request.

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
var url = "example.com/results";
var query = "cars";

osmosis
.post(url, { query: query, page: 1 })

// this follow request has high priority
.follow('a.result', {
    next: function(resultsPage, data, next) {
        var page = resultsPage.get('select.pages option:selected').content();
        this.request('post', url, { query: query, page: page+1 }, next);
        // this request has low priority
    }
})
```

Note that in this example `next` option provides callback function rather than a CSS selector. The first thing that the function does is search the `resultsPage` context for a `<select>` element. The currently selected `<option>` tells us what page we're on. We then send a POST request for the next page.

Also, note that instead of creating a callback function for the 3rd argument of `this.request`, we simply pass the `next` function that's already provided. This is equivalent to:

```javascript
...
next: function(currentPage, data, next) {
    this.request('post', url, { page: page+1 }, function(err, nextPage) {
        next(nextPage, data);
    })
}
...
```