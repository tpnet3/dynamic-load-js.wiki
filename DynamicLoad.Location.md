# Example
## uri
```javascript
// given URL http://example.com/#!/some/path?foo=bar&baz=xoxo#what
var absUrl = DynamocLoad.Location.uri(); // "/some/path?foo=bar&baz=xoxo#what"
```
## path
```javascript
// given URL http://example.com/#!/some/path?foo=bar&baz=xoxo#what
var absUrl = DynamocLoad.Location.path(); // "/some/path"
```
## query
```javascript
// given URL http://example.com/#!/some/path?foo=bar&baz=xoxo#what
var absUrl = DynamocLoad.Location.query(); // "?foo=bar&baz=xoxo"
```
```javascript
// given URL http://example.com/#!/some/path?foo=bar&baz=xoxo#what
var absUrl = DynamocLoad.Location.query("foo"); // "bar"
```
## hash
```javascript
// given URL http://example.com/#!/some/path?foo=bar&baz=xoxo#what
var absUrl = DynamocLoad.Location.hash(); // "what"
```