HTTP stands for Hypertext Transfer Protocol. It's a stateless, application-layer protocol for communicating between distributed systems, and is the foundation of the modern web.
* HTTP allows for communication between a variety of hosts and clients, and supports a mixture of network configurations.
* This makes HTTP a stateless protocol. 
    * The communication usually takes place over TCP/IP, but any reliable transport can be used. The default port for TCP/IP is 80, but other ports can also be used.
* Communication between a host and a client occurs, via a request/response pair. The client initiates an HTTP request message, which is serviced through a HTTP response message in return.

#### Parts of a URL
[View the link here](https://cdn.tutsplus.com/net/authors/jeremymcpeak/http1-url-structure.png)

#### Request Verbs
* GET: fetch an existing resource. The URL contains all the necessary information the server needs to locate and return the resource.
* POST: create a new resource. POST requests usually carry a payload that specifies the data for the new resource.
* PUT: update an existing resource. The payload may contain the updated data for the resource.
* DELETE: delete an existing resource.
* HEAD: this is similar to GET, but without the message body. It's used to retrieve the server headers for a particular resource, generally to check if the resource has changed, via timestamps.
* TRACE: used to retrieve the hops that a request takes to round trip from the server. Each intermediate proxy or gateway would inject its IP or DNS name into the Via header field. This can be used for diagnostic purposes.
* OPTIONS: used to retrieve the server capabilities. On the client-side, it can be used to modify the request based on what the server can support.

#### Status Codes
* 1xx: Informational Messages
* 2xx: Successful
* 3xx: Redirection
* 4xx: Client Error
* 5xx: Server Error

#### Request and Response Message Formats 
```
message = <start-line>
          *(<message-header>)
          CRLF
          [<message-body>]

<start-line> = Request-Line | Status-Line 
<message-header> = Field-Name ':' Field-Value
```
#### General Headers 
* There are a few headers (general headers) that are shared by both request and response messages:
```
general-header = Cache-Control            
               | Connection        
               | Date              
               | Pragma            
               | Trailer           
               | Transfer-Encoding 
               | Upgrade           
               | Via               
               | Warning
```
* Via header is used in a TRACE message and updated by all intermittent proxies and gateways
* Pragma is considered a custom header and may be used to include implementation-specific headers. The most commonly used pragma-directive is Pragma: no-cache, which really is Cache-Control: no-cache under HTTP/1.1. This will be covered in Part 2 of the article.
* The Date header field is used to timestamp the request/response message
* Upgrade is used to switch protocols and allow a smooth transition to a newer protocol.
* Transfer-Encoding is generally used to break the response into smaller parts with the Transfer-Encoding: chunked value. This is a new header in HTTP/1.1 and allows for streaming of response to the client instead of one big payload.

#### Entity Headers 
* Provides meta-information about the content 
```
entity-header  = Allow                    
               | Content-Encoding  
               | Content-Language  
               | Content-Length    
               | Content-Location  
               | Content-MD5       
               | Content-Range     
               | Content-Type      
               | Expires           
               | Last-Modified
```

#### Request Format
```
Request-Line = Method SP URI SP HTTP-Version CRLF
Method = "OPTIONS"
       | "HEAD"  
       | "GET"  
       | "POST"  
       | "PUT"  
       | "DELETE"  
       | "TRACE"
```

#### Response Format 
Status-Line = HTTP-Version SP Status-Code SP Reason-Phrase CRLF

#### Tools to View HTTP Traffic 
* Chrome/Webkit inspector - favorite amongst web developers
* Fiddler - Windows Machines
* Charles Proxy - OSX
* curl, tcpdump, tshark - Command Line 
