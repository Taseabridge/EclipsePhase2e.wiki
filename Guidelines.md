# JavaScript

## Language

### Semicolon

* Use a semicolon to clearly state your intent to terminate a statement.

```js
function f(){
    return
    true;
}
f();
// => `undefined`

function f(){
    return true;
}
f();
// => true
```