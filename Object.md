# Base Object

The base object has a few standard functions we can call. Setup and Update. Depending on where the object lives and what it does, it may not require either of the functions.

# Setup

When Setup is called it gets passed a Canvas Context object. If you need anything to be run before update gets called put it here.

A normal setup function would look like this.

```javascript
local.setup(context) {
    this.context = context;
    // run anything else the function needs setup
};
``` 

# Update

