# Foundry

## Document.update()

### Update Array

As with everything, only calling `Document.update()` makes real changes. With Array fields additionally, one cannot just call it with the array after push, either a new Array needs to be constructed explicitly, or the following syntax does it inline:
```js
await item.update({ "system.skill.categories": [...item.system.skill.categories, "know"] });
```
creating a new Array from the old values, plus the new value/s. You cannot push to the existing Array, and call `.update()` with it, as (claimed in discord) the mixin code will see it as the same Array and skip updating it.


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

**References**: [\[Flanagan2020\]](#Flanagan2020)

# Bibliography

* <a name="Flanagan2020"></a>
  \[Flanagan2020]:  D. Flanagan. JavaScript The Definitive Guide (O'Reilly, 2020).