If you want to proxy requests using supreme-api you can simply specify a `proxy` as a convenience method by calling `.defaults({'proxy':'http://lolthisismyproxy.com'})`

Example:
```javascript
const supreme = require('supreme-api').defaults({
    proxy: 'http://lolthisismyproxy.com'
})
```