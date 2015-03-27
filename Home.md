#Command reference

####.parse(string)

Parse an HTML or XML string

####.[post|get](url, [data], [opts])

HTTP request. Relative URLs are accepted.

#####opts

- next: selector

    Continue to the next page from the URL found in `selector`.
    
- next: callback(context, data, next)

    Alternatively, a callback function can provide the next page
    by calling next(context, [data]);
    
- stop: callback

    If callback returns true, `next` will stop.

####.find(selector, [opts])

Find elements based on `selector` within the current context

#####opts

- next: [selector]

    Continue to the next page from the URL found in `selector`.
    
- next: callback(context, data, next)

    Alternatively, a callback function can provide the next page
    by calling next(context, [data]);
    
- stop: [callback]
    
    If callback returns true, `next` will stop.

####.follow([selector], [opts])

Follow URLs found within the element text or `attr`

####.set([args])

Find and set values for the `data` object

```javascript
// set 'title' to current element text
o.set('title')

// set 'title' to text of 'a.title'
o.set('title', 'a.title')

// set multiple
o.set({
	// set 'title' to text of 'a.title'
	'title':  'a.title',
	// set 'description' to text of 'p.description'
	'description': 'p.description',
	// set 'url' to 'a.permalink' href attribute
	'url': 'a.permalink @href',
	// set 'images[]' to the 'src' attribute of each '<img>'
	'images[]': 'img @src',
});
```

####.then(callback(context, data, next))

Calls `callback` with the context of the current element.
To continue, the callback must call `next([context], [data])` at least once.
The `context` argument can optionally be a new context. The context is a [libxmljs `Element`](https://github.com/polotek/libxmljs/wiki/Element) object representing the current HTML/XML element.

The `then` promise has these functions built-in to its `this` value:

* this.request(method, url, [data], callback([err], context))
* this.log(msg)
* this.debug(msg)
* this.error(msg)

#####Example: Find and follow links
```javascript
o.then(function(context, data, next) {
	var links = context.find('a');
	this.log('found '+links.length+' links');
	links.forEach(function(link) {
		next(link, data);
	});
})
```

####.data(callback(data))

Get data stored via `set`

####.done(callback)

Calls `callback` when parsing has completely finished

####.log(callback(msg))

Call `callback` when any log messages are received

####.error(callback(msg))

Call `callback` when any error messages are received

####.debug(callback(msg))

Call `callback` when any debug messages are received
