Basic access authentication is a method for an HTTP user agent (IE: a web browser) to provide a username and password when making a request. 

* It's the simplest technique for enforcing access controls to web resources - does not require cookies, session identifiers or login pages. Instead, it uses standard fields in the HTTP header, removing the need for handshakes. 
* Basic authentication provides no confidentiality protection for the transmitted credentials. They are merely encoded wit Base64 in transit BUT not encrypted or hashed in any way. 