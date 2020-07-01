# var, let, const
# function, arrow function
# callback, promise
# closure
# Immutable and mutable
# Hoisting
# Promise

### Promise.all(iterable)
Wait for all promises to be resolved, or for any to be rejected.
### Promise.allSettled(iterable)
Wait until all promises have settled (each may resolve or reject).
### Promise.race(iterable)
Wait until any of the promises is resolved or rejected.

### Promise.prototype.catch()
Appends a rejection handler callback to the promise, and returns a new promise resolving to the return value of the callback if it is called, or to its original fulfillment value if the promise is instead fulfilled.
### Promise.prototype.then()
Appends fulfillment and rejection handlers to the promise, and returns a new promise resolving to the return value of the called handler, or to its original settled value if the promise was not handled (i.e. if the relevant handler onFulfilled or onRejected is not a function).
### Promise.prototype.finally()
Appends a handler to the promise, and returns a new promise that is resolved when the original promise is resolved. The handler is called when the promise is settled, whether fulfilled or rejected.

