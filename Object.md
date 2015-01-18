# Base Object

The base object has a few standard functions we can call. Setup and Update. Depending on where the object lives and what it does, it may not require either of the functions.

A normal object would look something like this.
```javascript
object(config) {
    var local = {
        context: null
    };
    // This will copy everything from config into local;
    // overriding anything conflicting inside local.
    easyFrame.base.newObject(config, local); 

    local.setup(context) {
        this.context = context;
    };

    local.update(frame) {
        // run update code
    };

    return local;
};

```

When the function above gets run, it returns a object that has two functions and a null key called 'context'. Feel free to structure your code any way you like. Your code doesn't have to look anything like mine, but you should end up with a object that supports both functions and a context.
## Setup

When Setup is called it gets passed a Canvas Context object. If you need anything to be run before update gets called put it here.

A normal setup function would look like this.

```javascript
setup(context) {
    this.context = context;
    // Run anything else the function needs setup
};
``` 

## Update

When Update is called it gets passed a frame (Link frame to loop) object.

```javascript
update(frame) {
    // Run and update code here
};
```
