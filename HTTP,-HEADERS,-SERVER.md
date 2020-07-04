# HTTP Requests
* HTTP requests are messages sent by the client to initiate an action on the server. Their start-line contain three elements:
* An HTTP method, a verb (like GET, PUT or POST) or a noun (like HEAD or OPTIONS), that describes the action to be performed.
* The request target, usually a URL,
* The HTTP version

# Commonly Used Headers

## Caching
 

### Age
The time, in seconds, that the object has been in a proxy cache.
Age: 24

### Cache-Control
Directives for caching mechanisms in both requests and responses.
Cache-Control 
Cache-Control: max-age=<seconds>
Cache-Control: no-cache

### Clear-Site-Data
Clears browsing data (e.g. cookies, storage, cache) associated with the requesting website.


### Expires
The date/time after which the response is considered stale.
Expires: Wed, 21 Oct 2015 07:28:00 GMT

### Connection
Controls whether the network connection stays open after the current transaction finishes.
Connection: keep-alive
Connection: close

### Keep-Alive
Controls how long a persistent connection should stay open.
Keep-Alive: timeout=5, max=1000

### Access-Control-Allow-Origin
The Access-Control-Allow-Origin response header indicates whether the response can be shared with requesting code from the given origin.

Access-Control-Allow-Origin: *
Access-Control-Allow-Origin: <origin>
Access-Control-Allow-Origin: null

### Content-Disposition
Indicates if the resource transmitted should be displayed inline (default behavior without the header), or if it should be handled like a download and the browser should present a “Save As” dialog.

### Accept
Informs the server about the types of data that can be sent back.
Accept: text/html
Accept: image/*
Accept: */*
Accept: text/html, application/xhtml+xml, application/xml;q=0.9, */*;q=0.8

### Accept-Charset
Which character encodings the client understands.
Accept-Charset: utf-8, iso-8859-1;q=0.5

### Accept-Encoding
The encoding algorithm, usually a compression algorithm, that can be used on the resource sent back.
Accept-Encoding: gzip
Accept-Encoding: compress
Accept-Encoding: deflate

### Accept-Language
Informs the server about the human language the server is expected to send back. This is a hint and is not necessarily under the full control of the user: the server should always pay attention not to override an explicit user choice (like selecting a language from a dropdown).
Accept-Language: fr-CH, fr;q=0.9, en;q=0.8, de;q=0.7, *;q=0.5

### Content-Disposition
Indicates if the resource transmitted should be displayed inline (default behavior without the header), or if it should be handled like a download and the browser should present a “Save As” dialog.

### Content-Length
The size of the resource, in decimal number of bytes.
### Content-Type
Indicates the media type of the resource.
### Content-Encoding
Used to specify the compression algorithm.
### Content-Language
Describes the human language(s) intended for the audience, so that it allows a user to differentiate according to the users' own preferred language.
### Content-Location
Indicates an alternate location for the returned data.




# List of HTTP status codes

1xx informational response – the request was received, continuing process
2xx successful – the request was successfully received, understood, and accepted
3xx redirection – further action needs to be taken in order to complete the request
4xx client error – the request contains bad syntax or cannot be fulfilled
5xx server error – the server failed to fulfil an apparently valid request

### 400 Bad Request
The server cannot or will not process the request due to an apparent client error (e.g., malformed request syntax, size too large, invalid request message framing, or deceptive request routing)

### 401 Unauthorized (RFC 7235)
Similar to 403 Forbidden, but specifically for use when authentication is required and has failed or has not yet been provided. The response must include a WWW-Authenticate header field containing a challenge applicable to the requested resource. See Basic access authentication and Digest access authentication.[32] 401 semantically means "unauthorised",[33] the user does not have valid authentication credentials for the target resource.

### 402 Payment Required

### 403 Forbidden
The request contained valid data and was understood by the server, but the server is refusing action. This may be due to the user not having the necessary permissions for a resource or needing an account of some sort, or attempting a prohibited action (e.g. creating a duplicate record where only one is allowed). This code is also typically used if the request provided authentication via the WWW-Authenticate header field, but the server did not accept that authentication. The request should not be repeated.

### 404 Not Found

# 500 Internal Server Error
A generic error message, given when an unexpected condition was encountered and no more specific message is suitable.[63]
### 501 Not Implemented
The server either does not recognize the request method, or it lacks the ability to fulfil the request. Usually this implies future availability (e.g., a new feature of a web-service API).[64]
### 502 Bad Gateway
The server was acting as a gateway or proxy and received an invalid response from the upstream server.[65]
### 503 Service Unavailable
The server cannot handle the request (because it is overloaded or down for maintenance). Generally, this is a temporary state.[66]
### 504 Gateway Timeout
The server was acting as a gateway or proxy and did not receive a timely response from the upstream server.[67]

# HTTP request methods
### GET
The GET method requests a representation of the specified resource. Requests using GET should only retrieve data.

### HEAD
The HEAD method asks for a response identical to that of a GET request, but without the response body.

### POST
The POST method is used to submit an entity to the specified resource, often causing a change in state or side effects on the server.

### PUT
The PUT method replaces all current representations of the target resource with the request payload.

### DELETE
The DELETE method deletes the specified resource.

### CONNECT
The CONNECT method establishes a tunnel to the server identified by the target resource.

### OPTIONS
The OPTIONS method is used to describe the communication options for the target resource.

### TRACE
The TRACE method performs a message loop-back test along the path to the target resource.

### PATCH
The PATCH method is used to apply partial modifications to a resource.

# Differences Between Forward Proxy and Reverse Proxy
The main difference between the two is that forward proxy is used by the client such as a web browser whereas reverse proxy is used by the server such as a web server. Forward proxy can reside in the same internal network as the client, or it can be on the Internet.

If a resource is download many times, then the proxy can cache the content on the server so next time when another computer download the same content, the proxy will send the content that is previously stored on the server to the computer.

Reverse proxy is mainly used by server admins to achieve load balancing and high availability. A website may have several web servers behind the reverse proxy. The reverse proxy server takes requests from the Internet and forward these requests to one of the web servers. 



# Microservices
Microservice architecture – a variant of the service-oriented architecture (SOA) structural style – arranges an application as a collection of loosely coupled services.

* Services in a microservice architecture (MSA) are often processes that communicate over a network to fulfill a goal using technology-agnostic protocols such as HTTP.
* Services in a microservice architecture are independently deployable.
* Services are organized around business capabilities.
* Services can be implemented using different programming languages, databases, hardware and software environment, depending on what fits best.
* Services are small in size, messaging-enabled, bounded by contexts, autonomously developed, independently deployable, decentralized and built and released with automated processes

### Modularity: 
This makes the application easier to understand, develop, test, and become more resilient to architecture erosion.[6] This benefit is often argued in comparison to the complexity of monolithic architectures.
### Scalability:
Since microservices are implemented and deployed independently of each other, i.e. they run within independent processes, they can be monitored and scaled independently.
### Integration of heterogeneous and legacy systems: 
microservices is considered as a viable mean for modernizing existing monolithic software application.[35][36] There are experience reports of several companies who have successfully replaced (parts of) their existing software by microservices, or are in the process of doing so.[37] The process for Software modernization of legacy applications is done using an incremental approach.[38]
### Distributed development:
it parallelizes development by enabling small autonomous teams to develop, deploy and scale their respective services independently.[39] It also allows the architecture of an individual service to emerge through continuous refactoring.[40] Microservice-based architectures facilitate continuous integration, continuous delivery and deployment.[41] [42]

