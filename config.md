The `.config` command sets configuration options for the preceding command.

```javascript
// set a proxy for `get`

osmosis
.get('example.com')
.config('proxy', 'localhost:8080')
```

If there is no preceding command, then the configuration options will be globally shared across all osmosis instances.

```javascript
// set a global proxy option
osmosis
.config('proxy', 'localhost:8080')
```

### Setting configuration options
```javascript

```

### Getting the current configuration options
```javascript
osmosis
...
.then(function() {
console.log("opts: ", this.config())
})
```