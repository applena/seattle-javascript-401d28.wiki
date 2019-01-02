# HTTP: The Protocol Every Web Developer Must Know
https://code.tutsplus.com/tutorials/http-the-protocol-every-web-developer-must-know-part-1--net-31177

* HTTP - hypertext transfer protocol
* protocol for communicating between distributed systems

## HTTP Basics
* allows communication between hosts and clients
* stateless protocol
* communication takes place over TCP/IP - default port is 80
* request/response pair - communication between host and client

### URLs
* URL = Uniform Resource Locators - the request message
* resource path in the URL defaults to 80 but can be set. It is the local path the resource on the server

### Verbs
* URLs give us the identity of the host but the action that should be performed on the host is specified via HTTP verbs. 
* the request verbs:
- GET - fetch an existing resource - the URL has all the data the server needs
- POST - create a new resource. usually carry a payload that is the data  for the new resource
- PUT - update an existing resource
- DELETE - delete and existing resource

* other verbs that HTTP supports:
- HEAD - similar to GET but without the message body - used to get the server headers and see if they have changed
- TRACE - retrieve the hops that a request takes to round trip from the server. used for diagnostic purposes
- OPTIONS - retrieve the server capabilities

## Status Codes
* status code = tells teh client how to interpret the server response
### 1xx: Informational Messages
* tells client to continue sending the request or ignore if it has already sent it
### 2xx: Successful
* tells teh client that the request was successful
* 200 OK = GET request
* 202 Accepted = request was accepted but may not include the resource in respone - good for Async
* 204 No Content
* 205 Reset Content
* 206 Partial Content
### 3xx: Redirection
* requires client to take additional action
* 301 Moved Permanently - go to a different URL
* 303 see other - temporarily moved to a new URL
* 304 Not Modified - resource has not changed so use the chached copy instead
### 4xx: Client Error
* Client is at fault
* 400 bad request
* 401 Unauthorized request - needs an authorization header
* 403 Forbidden - server denied access
* 404 Method Not Allowed - invalid HTTP verb used in request lin
* 409 Conflict - client is trying to modify a resource that is newer than the client' timestamp
### 5xx: Server Error
* Server is at falut
* 500 Internal Server Error
* 501 Not Implemented
* 503 Service Unavailable

## Message Formats
message = <start-line>
          *(<message-header>)
          CRLF
          [<message-body>]

<start-line> = Request-Line | Status-Line 
<message-header> = Field-Name ':' Field-Value

### General Headers
general-header = Cache-Control            
               | Connection        
               | Date    - timestamp the req/res message          
               | Pragma   - custom header used to include implementation-specific headers         
               | Trailer           
               | Transfer-Encoding - break the response into smaller parts
               | Upgrade   - used to switch protocols        
               | Via  - used in a TRACE message             
               | Warning

### Entity headers
* headers that include meta-information about the content
entity-header  = Allow                    
               | Content-Encoding  
               | Content-Language  
               | Content-Length    
               | Content-Location  
               | Content-MD5       
               | Content-Range     
               | Content-Type      
               | Expires  - timestamp of when entity expires         
               | Last-Modified

### Request Format
* same structure as entity headers but also a request line with looks like:
Request-Line = Method SP URI SP HTTP-Version CRLF
Method = "OPTIONS"
       | "HEAD"  
       | "GET"  
       | "POST"  
       | "PUT"  
       | "DELETE"  
       | "TRACE"

* this is a typical request message
GET /articles/http-basics HTTP/1.1
Host: www.articles.com
Connection: keep-alive
Cache-Control: no-cache
Pragma: no-cache
Accept: text/html,application/xhtml+xml,application/xml;q=0.9

* request headers are modifiers of the request message

### Response Format
* similar to request message except for the status line and headers. 
* status line structure:
Status-Line = HTTP-Version SP Status-Code SP Reason-Phrase 

* status Line example:
HTTP/1.1 200 OK

## Tools to View HTTP Traffic
* Chrome/Webkit Inspector - https://developer.chrome.com/devtools

## Using HTTP in Web Frameworks and Libraries
### Express JS
* server side framework - two tasks when dealing with HTTP messages:
1) Read URL fragments and request headers
2) Write response headers and body

* a sampling fo the request-related API:
req.body: get the request body.
req.query: get the query fragment of the URL.
req.originalUrl
req.host: reads the Host header field.
req.accepts: reads the acceptable MIME-types on the client side.
req.get OR req.header: read any header field passed as argument.

* response API:
res.status: set an explicit status code.
res.set: set a specific response header.
res.send: send HTML, JSON or an octet-stream.
res.sendFile: transfer a file to the client.
res.render: render an express view template.
res.redirect: redirect to a different route. Express automatically adds the default redirection code of 302.