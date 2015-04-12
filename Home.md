##Command reference

####.parse(string)

>Parse an HTML or XML string
>
>#####arguments
>_string_ - A string or buffer containing the HTML/XML data

####.\[post|get\](url, [data], [http_opts])

HTTP request. Relative URLs are accepted.

####.find(selector, ['.nextPage' or nextPage()])

Find elements based on `selector` within the current context

####.follow([selector], ['.nextPage' or nextPage()])

Follow URLs found within the element text or `attr`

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
