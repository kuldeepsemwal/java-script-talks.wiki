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

# Event-loop,Thread-pool.
In Node.js there are two types of threads: one Event Loop (aka the main loop, main thread, event thread, etc.), and a pool of k Workers in a Worker Pool (aka the threadpool).
 Event Loop, responding to incoming client requests by executing the appropriate callback.
 Event Loop will also fulfill the non-blocking asynchronous requests made by its callbacks, e.g., network I/O.

### I/O-intensive
DNS: dns.lookup(), dns.lookupService().
File System: All file system APIs except fs.FSWatcher() and those that are explicitly synchronous use libuv's threadpool.
### CPU-intensive
Crypto: crypto.pbkdf2(), crypto.scrypt(), crypto.randomBytes(), crypto.randomFill(), crypto.generateKeyPair().
Zlib: All zlib APIs except those that are explicitly synchronous use libuv's threadpool.


# Stream
Writable: streams to which data can be written (for example, fs.createWriteStream()).
Readable: streams from which data can be read (for example, fs.createReadStream()).

### Buffering
Both Writable and Readable streams will store data in an internal buffer that can be retrieved using writable.writableBuffer or readable.readableBuffer, respectively.

Examples of Writable streams include:

* HTTP requests, on the client
* HTTP responses, on the server
* fs write streams
* zlib streams
* crypto streams
* TCP sockets
* child process stdin
* process.stdout, process.stderr

### readable.pipe(destination[, options])
The readable.pipe() method attaches a Writable stream to the readable, causing it to switch automatically into flowing mode and push all of its data to the attached Writable. The flow of data will be automatically managed so that the destination Writable stream is not overwhelmed by a faster Readable stream.

const readable = getReadableStreamSomehow();
const writable = fs.createWriteStream('file.txt');
// All the data from readable goes into 'file.txt'.
readable.pipe(writable);

The readable.pipe() method returns a reference to the destination stream making it possible to set up chains of piped streams:

const r = fs.createReadStream('file.txt');
const z = zlib.createGzip();
const w = fs.createWriteStream('file.txt.gz');
r.pipe(z).pipe(w);

### readable.unpipe([destination])
The readable.unpipe() method detaches a Writable stream previously attached using the stream.pipe() method.











# Os module.
### os.cpus() 
Returns an array of objects containing information about each logical CPU core.
### os.freemem()
Returns the amount of free system memory in bytes as an integer.
### os.totalmem()
Returns the total amount of system memory in bytes as an integer.


# Process Module
### process.cpuUsage
The process.cpuUsage() method returns the user and system CPU time usage of the current process, in an object with properties user and system, whose values are microsecond values (millionth of a second). 
### process.env
The process.env property returns an object containing the user environment
### process.exit([code])
process.exit(1) -  Calling process.exit() will force the process to exit as quickly as possible even if there are still asynchronous operations pending that have not yet completed fully, including I/O operations to process.stdout and process.stderr.
### process.memoryUsage()
The process.memoryUsage() method returns an object describing the memory usage of the Node.js process measured in bytes.
For example, the code:

console.log(process.memoryUsage());
Will generate:

{
  rss: 4935680,
  heapTotal: 1826816,
  heapUsed: 650472,
  external: 49879,
  arrayBuffers: 9386
}

# Child Processes
* child_process.exec
* child_process.execFile
* child_process.fork
* child_process.spawn

# Cluster
A single instance of Node.js runs in a single thread. To take advantage of multi-core systems, the user will sometimes want to launch a cluster of Node.js processes to handle the load.
The worker processes are spawned using the child_process.fork() method, so that they can communicate with the parent via IPC and pass server handles back and forth.

# Global Objects
* __dirname
* __filename
* clearImmediate(immediateObject)
* clearInterval(intervalObject)
* clearTimeout(timeoutObject)
* exports
* module
* require()
* console
* global
* process
* setImmediate(callback[, ...args])
* setInterval(callback, delay[, ...args])
* setTimeout(callback, delay[, ...args])
* URL

# Errors
Standard JavaScript errors such as <EvalError>, <SyntaxError>, <RangeError>, <ReferenceError>, <TypeError>, and <URIError>.
### Error-first callbacks
Most asynchronous methods exposed by the Node.js core API follow an idiomatic pattern referred to as an error-first callback. With this pattern, a callback function is passed to the method as an argument. 

# Middleware
Middleware functions are functions that have access to the request object (req), the response object (res), and the next function in the application’s request-response cycle. The next function is a function in the Express router which, when invoked, executes the middleware succeeding the current middleware.

Middleware functions can perform the following tasks:

Execute any code.
Make changes to the request and the response objects.
End the request-response cycle.
Call the next middleware in the stack.
If the current middleware function does not end the request-response cycle, it must call next() to pass control to the next middleware function. Otherwise, the request will be left hanging.

### body-parser
Parse incoming request bodies in a middleware before your handlers, available under the req.body property.
This module provides the following parsers:

JSON body parser
Raw body parser
Text body parser
URL-encoded form body parser

For multipart bodies, you may be interested in the following modules:

busboy and connect-busboy
multiparty and connect-multiparty
formidable
multer















