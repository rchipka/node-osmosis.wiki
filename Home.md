##Command reference

###.parse( string )

>Parse an HTML or XML string
>
>#####Arguments:
>_string_ - A string or buffer containing the HTML/XML data

###.get / .post( url , [data] , [opts] , [callback] )

>HTTP request
>
>#####Arguments:
>_url_ - A string containing a URL, which can be relative to the current context.
>
>_data_ (optional) - An object containing GET query string data or POST request data.
>
>_opts_ (optional) - An object containing HTTP request options.
>
>_callback_ (optional) - A function called after making the request.
>Just like [.then](https://github.com/rc0x03/node-osmosis/wiki/05.-then), the callback function should have 3 arguments (`context`, `data`, `next`) and must call `next` at least once.

###.find( selector )

>Find elements based on `selector` within the current context

###.follow( [selector] )

>Follow URLs found within the element text or `attr`

###.page / .paginate( [command], selector , limit )

>Paginate/iterate `command` or the previous command `limit` times with new `param`.
>
>####command
>
>_command_ (optional) - An osmosis instance, usually `.get` or `.post`
>
>####param:
>_param_ (String) - A selector string for the element with the next page URL.
>
>_param_ (String) - A selector string for an element with the current page number.
> The element must be within a `<form>` element and must have a `name` attribute.
>
>####limit:
>
>_limit_ (Number) - The number of pages to load.

####.set([args])

Find and set values for the `data` object

####.then(callback(context, data, next))

Calls `callback` with the context of the current element.

####.data(callback(data))

Get data stored via `set`

####.log(callback(msg))

Call `callback` when any log messages are received

####.error(callback(msg))

Call `callback` when any error messages are received

####.debug(callback(msg))

Call `callback` when any debug messages are received

####.done(callback)

Calls `callback` when parsing has completely finished
