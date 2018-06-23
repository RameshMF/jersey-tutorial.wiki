Read this post: https://java-developers-guide.blogspot.com/2018/06/rest-architectural-elements.html

As stated earlier in the previous article of REST (Introduction to REST), the Representational State Transfer (REST) style is an abstraction of the architectural elements within a distributed hypermedia system. REST distinguishes three classes of architectural elements, they are:

* Connectors
* Components
* Data Elements

![REST Architectural Elements](http://file.mrbool.com/mrbool/articles/Manisha/RESTArchElements/RESTArchElements01.jpg)

## Connectors
Connectors represent the activities involved in accessing resources and transferring representations. Roles provide an interface for components to implement. REST encapsulates different activities of accessing and transferring representations into different connector types. The table below summarizes the connector types:

<table border="1">
	<tbody><tr>
		<td>Connector Type</td>
		<td>Description</td>
		<td>Example</td>
	</tr>
	<tr>
		<td>Client</td>
		<td>Sending requests, receiving responses.</td>
		<td>HTTP library</td>
	</tr>
	<tr>
		<td>Server</td>
		<td>Listening for requests, sending responses.</td>
		<td>Web Server API</td>
	</tr>
	<tr>
		<td>Cache</td>
		<td>Can be located at the client or server connector to save cacheable responses, can also be shared between several clients</td>
		<td>Browser cache</td>
	</tr>
	<tr>
		<td>Resolver</td>
		<td>Transforms resource identifiers into network addresses.</td>
		<td>bind (DNS lookup library)</td>
	</tr>
	<tr>
		<td>Tunnel</td>
		<td>Relays requests, any component can switch from active behavior to a tunnel behavior.</td>
		<td>SOCKS, SSL after HTTP CONNECT</td>
	</tr>
</tbody></table>

Components
In REST, the various software that interacts with one another are called components. They are categorized by roles summarized in the table below:

<table border="1">
	<tbody><tr>
		<td>Component Role</td>
		<td>Description</td>
		<td>Example</td>
	</tr>
	<tr>
		<td>Origin Server</td>
		<td>Uses a server connector to receive the request, and is the definitive source for representations of its resources. Each server provides a generic interface to its services as a resource hierarchy.</td>
		<td>Apache httpd, Microsoft IIS</td>
	</tr>
	<tr>
		<td>User Agent</td>
		<td>Uses a client connector to initiate a request and becomes 
the ultimate recipient of the response.</td>
		<td>Browser like Netscape Navigator etc</td>
	</tr>
	<tr>
		<td>Gateway</td>
		<td>Act as both, client and server in order to forward - with possible translation 
- requests and responses.</td>
		<td>Squid, CGI, Reverse Proxy</td>
	</tr>
	<tr>
		<td>Proxy</td>
		<td></td>
		<td>CERN Proxy, Netscape Proxy, Gauntlet</td>
	</tr>
</tbody></table>

Data Elements
The key aspect of REST is the state of the data elements, its components communicate by transferring representations of the current or desired state of data elements. REST identifies six data elements: a resource, resource identifier, resource metadata, representation, representation metadata, and control data, shown in the table below:

<table border="1">
	<tbody><tr>
		<td>Data Element</td>
		<td>Description</td>
		<td>Example</td>
	</tr>
	<tr>
		<td>Resource</td>
		<td>Any information that can be named is a resource. A resource is a conceptual mapping to a set of entities not the entity itself. Such a mapping can change over time. In general, a RESTful resource is anything that is addressable over the Web.</td>
		<td>Title of a movie from IMDb, A Flash movie from YouTube,  Images from Flickr etc</td>
	</tr>
	<tr>
		<td>Resource Identifier</td>
		<td>Every resource must have a name that uniquely identifies it. Under HTTP these are called URIs. Uniform Resource Identifier (URI) in a RESTful system is a hyperlink to a resource. It is the only means for clients and servers to exchange representations of resources.The relationship between URIs and resources is many to one. A resource can have multiple URIs which provide different information about the location of a resource.</td>
		<td></td>
	</tr>
	<tr>
		<td>Resource metadata</td>
		<td>This describes the resource. A metadata provides additional information such as location information, alternate resource identifiers for different formats or entity tag information about the resource itself.</td>
		<td>Source link, vary</td>
	</tr>
	<tr>
		<td>Representation</td>
		<td>It is something that is sent back and forth between clients and servers.  So, we never send or receive resources, only their representations. A representation captures the current or intended state of a resource. A particular resource may have multiple representations</td>
		<td>Sequence of bytes, HTML document, 
             archive document, image document</td>
	</tr>
	<tr>
		<td>Representation metadata</td>
		<td>This describes the representation.</td>
		<td>Headers (media-type)</td>
	</tr>
	<tr>
		<td>Control data</td>
		<td>This defines the purpose of a message between components, such as the action being requested.</td>
		<td>If-Modified-Since, If-Match</td>
	</tr>
</tbody></table>

Addressable means anything that can be accessed and transferred between clients and servers

Details of standardized format of a URI are as follows:

scheme://host:port/path?queryString#fragment

* scheme - It is the protocol you are using to communicate with. For RESTful web services, it is usually http or https.
* host - It is a DNS name or IP address
* port - This is optional and which is numeric The host and port represent the location of your resource on the network.
* path - This expression is a set of text segments delimited by the “/” character. Think of the path expression as a directory list of a file on your machine.
* ? - This character separates the path from the queryString.
queryString -This is a list of parameters represented as name/value pairs. Each pair is delimited with the “&” character. Here’s an example query string within a URI:
http://somedomain.com/customers?firsttName=Manisha&zipcode=411027

fragment: It is delimited by a “#” character. The fragment is usually used to point to a certain place in the document you are querying.


Read more: http://mrbool.com/rest-architectural-elements-and-constraints/29339#ixzz5IluSFZAd