
## What is `this` in javascript - a note from YDKJS
- this is a run time binding not an author time binding.

- 4 main call site rule:
> 1. default global binds to this when plain fn call (no strict mode in **invoked function**), a subtle but important detail: use strict in the callee function

> 2. implicit binding: call site has a context object `obj.foo()`

> 3. explicit binding
      - (hard binding) write a wrapper function
      
```javascript
    function bind(fn, obj) {
        return function() {
        fn.apply( obj, arguments );
       };
    }
```
       (es5+) gives bind function

> 4. `new` Binding

- Summary rule
> 1. Is the function called with new (new binding)? If so, this is the
     newly constructed object.
> 2. Is the function called with call or apply (explicit (hard) binding), even
     hidden inside a bind hard binding? If so, this is the explicitly
     specified object.
> 3. Is the function called with a context (implicit binding), otherwise
     known as an owning or containing object? If so, this is that context
     object.
> 4. Otherwise, default the this (default binding). If in strict mode,
     pick undefined, otherwise pick the global object

- Rule Exceptions
    1. When you pass `null` or `undefined` in `call`, `apply`, `bind`, you essentially 
 passe the default global binding.
    2. Indirect binding 
```javascript
    function foo() {
        console.log( this.a );
    }
    var a = 2;
    var o = { a: 3, foo: foo };
    var p = { a: 4 };
    o.foo(); // 3
    (p.foo = o.foo)();
    /* 
    The result value of the assignment expression p.foo = o.foo is a
    reference to just the underlying function object, the call-site 
    is just foo().
    
    */
```

- Soft Binding
```javascript
if (!Function.prototype.softBind) {
    Function.prototype.softBind = function(obj) {
        var fn = this,
            curried = [].slice.call( arguments, 1 ),
            bound = function bound() {
            // basically the apply here will change this binding to obj if this refers to global
            // or this is either undefined or null
                return fn.apply(
                    (!this ||
                        (typeof window !== "undefined" &&
                        this === window) ||
                        (typeof global !== "undefined" &&
                        this === global)
                    ) ? obj : this,
                    curried.concat.apply( curried, arguments ) // add extra arguments
                );
            };
        bound.prototype = Object.create( fn.prototype );
        return bound;
    };
}

// use: 
function foo() {
    console.log( this.a );
}

var a = 2;
var o = { a: 3, foo: foo };
var p = { a: 4 };

o.foo(); // 3
(p.foo = o.foo)(); // 2

```

- Lexical This
In ES6 Arrow functions, instead of using the four standard this rules, 
arrow-functions adopt the this binding from the enclosing (function or global) scope.
```javascript
function foo() {
    // foo returns an arrow function
    return (a) => {
        // `this` here is lexically adopted from `foo()`
        console.log( this.a );
    };
}

var obj1 = {
    a: 2
};

var obj2 = {
    a: 3
};

// does two things here:
// 1. execute foo(this = obj1) {...}
// 2. return the arrow function with its this binds to obj1 
var bar = foo.call( obj1 ); 
// call(this = obj2) will not override this!
// not even new!
bar.call( obj2 ); 
```
Since foo() was this-bound to obj1, bar (a reference to the returned arrow-function) will also be this-bound to obj1. 
The lexical binding of an arrow-function cannot be overridden (even with `new`!). Note we do have a solution for ES5 
```javascript
function foo() {
    var self = this; // lexical capture of `this`
    setTimeout( function(){
        console.log( self.a );
    }, 100 );
}

var obj = {
    a: 2
};

foo.call( obj ); // 2 use closure
```

### Conclusion

Determining the this binding for an executing function requires finding the direct call-site of that function. Once examined, four rules can be applied to the call-site, in this order of precedence:

- Called with new? Use the newly constructed object.

- Called with call or apply (or bind)? Use the specified object.

- Called with a context object owning the call? Use that context object.

- Default: undefined in strict mode, global object otherwise.

Be careful of accidental/unintentional invoking of the default binding rule. In cases where you want to "safely" ignore a this binding, a "DMZ" object like ø = Object.create(null) is a good placeholder value that protects the global object from unintended side-effects.

Instead of the four standard binding rules, ES6 arrow-functions use lexical scoping for this binding, which means they adopt the this binding (whatever it is) from its enclosing function call. They are essentially a syntactic replacement of self = this in pre-ES6 coding.