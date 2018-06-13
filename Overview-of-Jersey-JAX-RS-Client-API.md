Follow below standard steps to write Jersey JAX RS Client API
* Adding dependencies
* Creating and configuring a Client instance
* Targeting a web resource
* Identifying resource on WebTarget
* Invoking a HTTP request
* Complete Example
### Add dependencies to use Jersey JAX-RS Client support

Add dependencies when using the Jersey JAX-RS Client support
```xml
<!-- Required only when you are using JAX-RS Client -->
<dependency>
	<groupId>org.glassfish.jersey.core</groupId>
	<artifactId>jersey-client</artifactId>
	<version>${jersey.version}</version>
</dependency>
```
### Creating and configuring a Client instance

To utilize the client API it is first necessary to build an instance of a Client using one of the static ClientBuilder factory methods. Here's the most simple example:

```java
Client client = ClientBuilder.newClient();
```

A Client instance can be configured during creation by passing a ClientConfig to the newClient(Configurable) ClientBuilder factory method.

Example:shows a registration of custom client filters
```java
ClientConfig clientConfig = new ClientConfig();
clientConfig.register(MyClientResponseFilter.class);
clientConfig.register(new AnotherClientFilter());
Client client = ClientBuilder.newClient(clientConfig);
```
In the example, filters are registered using the ClientConfig.register(...) method.

### Targeting a web resource
Once you have a Client instance you can create a WebTarget from it.

```java
WebTarget webTarget = client.target("http://example.com/rest");
```
A Client contains several target(...) methods that allow for creation of WebTarget instance. In this case we're using target(String uri) version. The uri passed to the method as a String is the URI of the targeted web resource.
In more complex scenarios it could be the context root URI of the whole RESTful application, from which WebTarget instances representing individual resource targets can be derived and individually configured. This is possible, because JAX-RS WebTarget also implements Configurable:
```java
WebTarget webTarget = client.target("http://example.com/rest");
webTarget.register(FilterForExampleCom.class);
```

### Identifying resource on WebTarget
Let's assume we have a webTarget pointing at **"http://localhost:8080/jersey-crud-example/api"** URI that represents a context root of a RESTful application and there is a resource exposed on the URI "http://localhost:8080/jersey-crud-example/api/users". As already mentioned, a WebTarget instance can be used to derive other web targets. Use the following code to define a path to the resource.

```java
@Path("/users")
public class UserResource {
}
```

```java
WebTarget resourceWebTarget = webTarget.path("users");
````

Let's say there is a sub resource on the path "http://example.com/rest/resource/helloworld". You can derive a WebTarget for this resource simply by:

```java
WebTarget helloworldWebTarget = resourceWebTarget.path("helloworld");
```
Let's assume that the helloworld resource accepts a query param for GET requests which defines the greeting message. The next code snippet shows a code that creates a new WebTarget with the query param defined.
```java
WebTarget helloworldWebTargetWithQueryParam =
        helloworldWebTarget.queryParam("greeting", "Hi World!");
```

### Invoking a HTTP request
Let's now focus on invoking a GET HTTP request on the created web targets. To start building a new HTTP request invocation, we need to create a new **Invocation.Builder**.

```java
Invocation.Builder invocationBuilder =
        helloworldWebTargetWithQueryParam.request(MediaType.TEXT_PLAIN_TYPE);
invocationBuilder.header("some-header", "true");
```

Invoke GET request on invocationBuilder instance:
```java
Response response = invocationBuilder.get();
```
Now we can observe the returned response:

```java
System.out.println(response.getStatus());
System.out.println(response.readEntity(String.class));
```
Invoke POSTrequest on invocationBuilder instance:
```java
Response postResponse =
        helloworldWebTarget.request(MediaType.TEXT_PLAIN_TYPE)
                .post(Entity.entity("A string entity to be POSTed", MediaType.TEXT_PLAIN));
```

### Example summary
The following code puts together the pieces used in the earlier examples.
```java
ClientConfig clientConfig = new ClientConfig();
clientConfig.register(MyClientResponseFilter.class);
clientConfig.register(new AnotherClientFilter());
 
Client client = ClientBuilder.newClient(clientConfig);
client.register(ThirdClientFilter.class);
 
WebTarget webTarget = client.target("http://example.com/rest");
webTarget.register(FilterForExampleCom.class);
WebTarget resourceWebTarget = webTarget.path("resource");
WebTarget helloworldWebTarget = resourceWebTarget.path("helloworld");
WebTarget helloworldWebTargetWithQueryParam =
        helloworldWebTarget.queryParam("greeting", "Hi World!");
 
Invocation.Builder invocationBuilder =
        helloworldWebTargetWithQueryParam.request(MediaType.TEXT_PLAIN_TYPE);
invocationBuilder.header("some-header", "true");
 
Response response = invocationBuilder.get();
System.out.println(response.getStatus());
System.out.println(response.readEntity(String.class));
```
The above code can be refactored fluently
```java
Client client = ClientBuilder.newClient(new ClientConfig()
            .register(MyClientResponseFilter.class)
            .register(new AnotherClientFilter()));
 
String entity = client.target("http://example.com/rest")
            .register(FilterForExampleCom.class)
            .path("resource/helloworld")
            .queryParam("greeting", "Hi World!")
            .request(MediaType.TEXT_PLAIN_TYPE)
            .header("some-header", "true")
            .get(String.class);
```

 Here is another a very simple GET request returning a String representation (entity):
```java
String responseEntity = ClientBuilder.newClient()
            .target("http://example.com").path("resource/rest")
                        .request().get(String.class);
```