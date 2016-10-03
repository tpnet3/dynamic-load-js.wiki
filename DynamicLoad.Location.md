#Methods
##uri
```
// given URL http://example.com/#!/some/path?foo=bar&baz=xoxo#what
var absUrl = DynamocLoad.Location.uri(); // "/some/path?foo=bar&baz=xoxo#what"
```
##path
```
// given URL http://example.com/#!/some/path?foo=bar&baz=xoxo#what
var absUrl = DynamocLoad.Location.path(); // "/some/path"
```
##query
```
// given URL http://example.com/#!/some/path?foo=bar&baz=xoxo#what
var absUrl = DynamocLoad.Location.query(); // "?foo=bar&baz=xoxo"
```
```
// given URL http://example.com/#!/some/path?foo=bar&baz=xoxo#what
var absUrl = DynamocLoad.Location.query("foo"); // "bar"
```
##hash
```
// given URL http://example.com/#!/some/path?foo=bar&baz=xoxo#what
var absUrl = DynamocLoad.Location.hash(); // "what"
```