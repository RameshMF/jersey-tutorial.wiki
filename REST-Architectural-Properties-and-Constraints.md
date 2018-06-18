Representational State Transfer (REST) is an architectural style that defines a set of constraints and properties based on HTTP.
REST is an architectural style for building distributed systems based on hypermedia. REST is independent of any underlying protocol and is not necessarily tied to HTTP. However, most common REST implementations use HTTP as the application protocol, and this guide focuses on designing REST APIs for HTTP.

Let's discuss each character meaning used in `REST` word:

* **Resources**- You can think of those as the "nouns" of your system. For example, in a food-delivery service API, the nouns would be restaurant, menu, menu item, restaurant owner, etc. Those nouns are what hold the State, the "**S**" in REST.

* **Representations**- Representations are the way API clients see the resources. A RESTful API never hands resources directly to a user. Interactions happen only via representations of the real resource. For example, you can store all the menu items for a restaurant in a database table, but the representations of these items in your API might be a list of names and prices, perhaps filtered to reflect restrictions specified by the user. To do this, we use media types such as JSON and XML. That's why REST is "**RE**"presentational.

* **Actions**- Because API clients do not have direct access to resources, they need actions to alter the state of a resource. Those actions are the verbs of our system. They are what "transfer" the state, the "**T**" of REST.

## Architectural properties

The constraints of the REST architectural style affect the following architectural properties:
### Performance
The term performance means different things to different people. To end users, high performance means that when they click on a link, or click on a buy button on an e-store, they get immediate results; to developers, it means solving the typical problem of service availability and supporting architectures that are scalable.

REST can support the Performance goal by using caches to keep available data close to where it is being processed. It can further help by minimizing overhead associated with setting up complex interactions by keeping each interaction simple and self-contained (as a request-response pair).

### Scalability
Scalability, in the context of the Web, means to consistently provide service regardless of the increase or decrease of web users.

REST-style architectures support load balancing across service instances via the Layered System and Uniform Interface constraints. This can be further simplified through the Stateless constraint, which structures interactions as request-response pairs that can each be handled by services independently of other requests. There is no need to keep directing the same service consumer to the same service instance or to synchronize session state explicitly between service instances; the session data is contained in each request.

### Simplicity
By separating the functionality within components in a system, we can induce the simplicity to the architectural styles. If functionality can be allocated such that each component is less complex, then they will be easier to understand and implement.

The major contribution of REST to Simplicity is the Uniform Interface constraint. Overall system architecture is simplified and the visibility of interactions is improved. The functionality encapsulated by services is abstracted from the underlying interface implementation.

### Modifiability
The requirements for any architecture are bound to change over time. Modifiability represents the ease at which changes can be incorporated in the architecture.

Modifiability in REST-style architecture is further broken down into the following areas:

* **Evolvability** - Represents the degree to which a component can be re-factored without impacting other parts of the architecture.
* **Extensibility** - The ability to add functionality to the architecture (even while solutions are running)
* **Customizability** - The ability to temporarily modify parts of a solution to perform special types of tasks
* **Configurability** - The ability to permanently modify parts of an architecture
* **Reusability** - The ability to add new solutions to architecture that reuse existing services, middleware, methods, and media types, without modification.
Modifiability is particularly important for larger distributed architectures where it is not possible to redeploy the entire environment every time an architectural improvement is made.

### Visibility
Visibility refers to the ability of a component to monitor or mediate the interaction between two components. REST supports visibility through Uniform Interface constraint. Visibility can enable:

* Improved performance via shared caching of interactions,
* Scalability through layered services,
* Reliability through reflective monitoring
* Security by allowing the interactions to be inspected by mediators
### Portability
Portability represents the each with which a system can be moved from one deployed location to other.
portability of components by moving program code with the data;
In REST architecture style, the client/server constraint helps improve the UI portability.

### Reliability
Reliability of a distributed architecture is the degree to which its solutions and services (and underlying infrastructure) are susceptible to failure. An architecture style can improve the reliability by avoiding single points of failure, using failover mechanisms, and relying on monitoring features that can dynamically anticipate and responds to failure conditions.

## Architectural constraints

REST constraints are design rules that are applied to establish the distinct characteristics of the REST architectural style. If you follow all constraints designed by the REST architectural style your systems is considered RESTful.

These constraints don't dictate what kind of technology to use; they only define how data is transferred between components and what benefits we get following the guidelines. Therefore, a RESTful system can be implemented in any networking architecture available.

* Client-Server
* Stateless
* Cacheable
* Uniform Interface
* Layered System
* Code On Demand (Optional)
Let us see what each of these constraints mean:

### Client-Server
This is a major constraint and it simply requires the existence of a client component that sends requests and a server component that receives requests. After receiving a request the server may also issue a response to the client. This constraint is based on the principle of Separation of concerns.

![Separation of concerns](http://file.mrbool.com/mrbool/articles/Manisha/RESTArchElements/RESTArchElements02.jpg)

**Note:** Concerns are the different aspects of software functionality. For instance, the "business logic" of software is a concern, and the interface through which a person uses this logic is another. The separation of concerns is keeping the code for each of these concerns separate. Changing the interface should not require changing the business logic code, and vice versa. Model-View-Controller (MVC) design pattern is an excellent example of separating these concerns for better software maintainability.

Applying separation of concerns: Client-Server as in the diagram above:

* Separates user interface concerns from data storage concerns.
* Improves portability of interface across multiple platforms.
* Improves scalability by simplifying server components.
* Allows the components to evolve independently.

### Stateless
The notion of statelessness is defined from the perspective of the server. The constraint says that the server should not remember the state of the application. As a consequence, the client should send all information necessary for execution along with each request, because the server cannot reuse information from previous requests as it didn’t memorize them. All info needed is in message.

![](http://file.mrbool.com/mrbool/articles/Manisha/RESTArchElements/RESTArchElements03.jpg)
Figure 3: Stateless

By applying statelessness constraint:

* Session state is kept entirely on the client.
* Visibility is improved since a monitoring system does not have to look beyond a single request.
* Reliability is improved due to easier recoverability from partial failures.
* Scalability is improved due to not having to allocate resources for storing state
* Server does not have to manage resource usage across requests.
Stateless constraint has following tradeoffs:

* Reduced Network Performance
* Reduced server control over application consistency

### Cacheable
REST includes cache constraints so that the "second fetch" doesn't have to be made at all if the data is already sitting in your local cache (or can be a request that only uses partial network resources if the cache is an intermediary or server-side). If your data can be designed in such a way to take advantage of this, you can reduce total network traffic by orders of magnitude.
![](http://file.mrbool.com/mrbool/articles/Manisha/RESTArchElements/RESTArchElements03.jpg)
Figure 4: Cacheable

By adding optional non-shared caching:

* Data within a response to a request is implicitly or explicitly labeled as cacheable or non cacheable.
* If a response is cacheable, then a client cache is given the right to reuse that response data for later, equivalent requests.
* Improves efficiency, scalability and user perceived performance.
* Tradeoff: cacheable constraint reduces Reliability.

### Uniform Interface
The uniform interface constraint at a high level means the interface for a component needs to be generic as possible. It simplifies and decouples the architecture, which enables each part of the architecture to evolve independently.
![](http://file.mrbool.com/mrbool/articles/Manisha/RESTArchElements/RESTArchElements05.jpg)
Figure 5: Uniform Interface

By applying uniform interface constraint:

Overall system architecture is simplified and the visibility of interactions is improved.
Implementations are decoupled from the services they provide and encourage independent evolvability.
Trade off: Degrades efficiency since information is transferred in a standardized form rather than one which is specific to application's needs.
Further a uniform interface has four sub-constraints

* Identification of resources.
* Manipulation of resources through representations
* Self descriptive messages
* Hypermedia as the engine of application state (HATEOAS)

**Identification of resources**

Each resource must have a specific and cohesive URI to be made available.
REST APIs are designed around resources, which are any kind of object, data, or service that can be accessed by the client.

A resource has an identifier, which is a URI that uniquely identifies that resource. For example, the URI for a particular customer order might be:

```
http://adventure-works.com/orders/1
```
Resource representation – Is how the resource will return to the client. This representation can be in HTML, XML, JSON, TXT, and more.
Clients interact with a service by exchanging representations of resources. Many web APIs use JSON as the exchange format. For example, a GET request to the URI listed above might return this response body:

```json
{"orderId":1,"orderValue":99.90,"productId":1,"quantity":1}
```
**Self-descriptive Messages**

Each message includes enough information to describe how to process the message. Beyond what we have seen so far, the passage of meta information is needed (metadata) in the request and response. Some of this information are: HTTP response code, Host, Content-Type etc. Taking as an example the same URI as we have just seen:
```
GET /#!/user/ramesh HTTP/1.1
User-Agent: Chrome/37.0.2062.94
Accept: application/json
Host: exampledomain.com
```
**Hypermedia as the Engine of Application State (HATEOAS)**

REST APIs are driven by hypermedia links that are contained in the representation. For example, the following shows a JSON representation of an order. It contains links to get or update the customer associated with the order.

Just one example:
```json
{
    "orderID":3,
    "productID":2,
    "quantity":4,
    "orderValue":16.60,
    "links": [
        {"rel":"product","href":"http://adventure-works.com/customers/3", "action":"GET" },
        {"rel":"product","href":"http://adventure-works.com/customers/3", "action":"PUT" } 
    ]
} 
```

### Layered System
There are many layers between the client and the server. These are called intermediaries and can be added at various points in the request-response path without changing the interfaces between components, where they do things to passing messages such as translation or improving performance with caching. Intermediaries include proxies and gateways.

Proxies are chosen by the client, while gateways are chosen by the origin server or are imposed by the network.
![](http://file.mrbool.com/mrbool/articles/Manisha/RESTArchElements/RESTArchElements06.jpg)
Figure 6: Layered System

By applying a layered system constraint:

* Similar to client-server constraint this constraint improves simplicity by separating concerns.
* Can be used to encapsulate legacy services or protect new services from legacy clients.
* Intermediaries can be used to improve system scalability by enabling load balancing
* Placing shared caches at boundaries of organizational domain can result in significant benefits. Can also enforce security policies e.g. firewall.
* Intermediaries can actively transform message content since messages are self descriptive and their semantics are visible to the intermediaries
Trade off: Adds overhead and latency and reduce user perceived performance.
### Code on Demand
Code on demand is an optional constraint. It allows a client to download and execute code from a server.
![](http://file.mrbool.com/mrbool/articles/Manisha/RESTArchElements/RESTArchElements07.jpg)
Figure 7: Code on demand

By applying Code on demand constraint:

* Simplifies clients, hence promotes the reduced coupling of features.
* Improves scalability by virtue of the server off-loading work onto the clients.
* Trade off: Reduces visibility generated by the code itself, which is hard for an intermediary to interpret.


Read more: http://mrbool.com/rest-architectural-elements-and-constraints/29339#ixzz5IlrorSjx
