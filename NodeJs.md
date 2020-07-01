# Pro and Cons of NodeJs?

# Why NodeJs is single threaded?
All javascript code, v8 engine and the event loop run in one thread.

# Difference between Blocking and Non-blocking?

# Difference between Async and Sync?
When you execute something synchronously, you wait for it to finish before moving on to another task. When you execute something asynchronously, you can move on to another task before it finishes.
Node.js is fast because it provide asynchronous APIs for all expensive operations, like network access or filesystem

# Callback
Node.js, being an asynchronous platform, doesn't wait around for things like file I/O to finish - Node.js uses callbacks.
A callback is a function called at the completion of a given task; this prevents any blocking, and allows other code to be run in the meantime.

# Callback, Promise, Async-await.

# Event-loop.

# Thread, Thread-pool.

# Global Objects.

# Os module.
### os.cpus() 
Returns an array of objects containing information about each logical CPU core.
### os.freemem()
Returns the amount of free system memory in bytes as an integer.
### os.totalmem()
Returns the total amount of system memory in bytes as an integer.


# Process Module

