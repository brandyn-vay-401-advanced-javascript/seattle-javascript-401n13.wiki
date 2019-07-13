1. HTTP
  * Hypertext Transfer Protocol(HTTP).
  * It's a stateless, application-layer protocol for communicating between distributed systems, and is the foundation of the modern web
  * HTTP allows for communication between a variety of hosts and clients, and supports a mixture of network configurations.
  * URLs
    * Uniform Resource Locators (URLs)
    * Default port is 80
    * [URL Diagram](https://cdn.tutsplus.com/net/authors/jeremymcpeak/http1-url-structure.png)
    * URLs reveal the identity of the particular host with which we want to communicate
  * 

---

2. HTTP Methods
* The most popular and most tools and frameworks expose these request verbs:
  * **GET**: fetch an existing resource. The URL contains all the necessary information the server needs to locate and return the resource.
  * **POST**: create a new resource. POST requests usually carry a payload that specifies the data for the new resource.
  * **PUT**: update an existing resource. The payload may contain the updated data for the resource.
  * **DELETE:** delete an existing resource.
* Lesser Used Methods
  * **HEAD**: this is similar to GET, but without the message body. It's used to retrieve the server headers for a particular resource, generally to check if the resource has changed, via timestamps.
  * **TRACE**: used to retrieve the hops that a request takes to round trip from the server. Each intermediate proxy or gateway would inject its IP or DNS name into the Via header field. This can be used for diagnostic purposes.
  * **OPTIONS**: used to retrieve the server capabilities. On the client-side, it can be used to modify the request based on what the server can support.

---

3. REST API
  * REST is Representational State Transfer
  * Architecture style for designing network applications
  * Relies on HTTP
  * Treats server objects as resources that can be created or destroyed
  * Can be used by virtually any programming language