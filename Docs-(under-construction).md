# supreme-api documentation

`.getItem(link[, callback])`
+ link : Product link from supremenewyork.com `string`
+ callback : The callback to be called when the event occurs. `function`

Retrieves product information from a valid supremenewyork.com product link, returns an `object` containing product information.

Example:
```javascript
supreme.getItem('http://www.supremenewyork.com/shop/jackets/fman5r0xy/aw5dopam2', (item, err) => {
    if (err) {
        console.log(err);
        return err;
    }
    console.log(item);
});
```