# The command chain

The first commands usually issued are `config`, `get`, `post`, or `parse`. `config`

# HTTP Requests

HTTP requests are automatically deferred by Osmosis' internal request queue. Requests that occur further down the command chain will be loaded first. The last-in first-out nature of the built-in request queue ensures that less data will be stored in RAM.