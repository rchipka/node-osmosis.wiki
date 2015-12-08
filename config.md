The `.config` command sets configuration options for the preceding command. If there is no preceding command, then the configuration options will be globally shared across all osmosis instances.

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