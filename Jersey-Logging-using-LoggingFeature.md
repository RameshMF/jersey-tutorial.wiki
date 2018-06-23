## Overview 

Jersey Logging supports the logging request and response via internal client and server filters, which are configured and registered by `LoggingFeature` properties. `LoggingFeature` has been introduced in **Jersey 2.23** version and deprecates an older **LoggingFilter**.

### Logging on the Server side

How to enable Jersey logging on server side using **LoggingFeature**?
The **LoggingFeature** might be registered explicitly on **ResourceConfig** for server-side logging.
Example:
```java
package com.javadevelopersguide.jersey.config;

import java.util.logging.Level;
import java.util.logging.Logger;

import javax.ws.rs.ApplicationPath;

import org.glassfish.jersey.logging.LoggingFeature;
import org.glassfish.jersey.server.ResourceConfig;

@ApplicationPath("resources")
public class AppResourceConfig extends ResourceConfig {
	public AppResourceConfig() {
		packages("com.javadevelopersguide.jersey.resources");
		register(new LoggingFeature(Logger.getLogger(LoggingFeature.DEFAULT_LOGGER_NAME),
				Level.INFO, LoggingFeature.Verbosity.PAYLOAD_ANY, 10000));
	}
}
```
Register **LoggingFeature** to ResourceConfig class and the Configurable options.
```java
register(new LoggingFeature(Logger.getLogger(LoggingFeature.DEFAULT_LOGGER_NAME),
				Level.INFO, LoggingFeature.Verbosity.PAYLOAD_ANY, 10000));
```
**Configurable options**

**Logger name**

Defines a logger used to log request and response messages.

Default value is **LoggingFeature.DEFAULT_LOGGER_NAME**.

**Logger level**

Defines level that will be used to log messages by logging filters. Messages will be logged only if the effective level of the logger allows it.

Default value is **LoggingFeature.DEFAULT_LOGGER_LEVEL.**

**Verbosity**

Verbosity determines how detailed message will be logged. See LoggingFeature.Verbosity javadoc.

The lowest verbosity LoggingFeature.Verbosity.HEADERS_ONLY will log only request/response headers.

The medium verbosity (LoggingFeature.Verbosity.PAYLOAD_TEXT) will log request/response headers, as well as an entity if considered a readable text. The entity is considered a readable text, if MediaType is text/* or is one of

* application/atom+xml

* application/json

* application/svg+xml

* application/x-www-form-urlencoded

* application/xhtml+xml

* application/xml

The highest verbosity **LoggingFeature.Verbosity.PAYLOAD**_ANY will log all types of an entity (besides the request/response headers.

Note that the entity is logged up to the specified maximum number of bytes (see LoggingFeature.LOGGING_FEATURE_MAX_ENTITY_SIZE).

Default value is LoggingFeature.DEFAULT_VERBOSITY.

**Maximum entity size**

Maximum number of entity bytes to be logged (and buffered) - if the entity is larger, logging filter will print (and buffer in memory) only the specified number of bytes and print "...more..." string at the end. Negative values are interpreted as zero.

Default value **LoggingFeature.DEFAULT_MAX_ENTITY_SIZE**.

An example of server-side logging with entity Hello World!
```
Jun 13, 2018 5:27:46 PM org.glassfish.jersey.logging.LoggingInterceptor log
INFO: 4 * Server has received a request on thread http-nio-8080-exec-3
4 > GET http://localhost:8080/jersey-logging-server-client-example/resources/helloworld
4 > accept: text/html,application/xhtml+xml,application/xml;q=0.9,image/webp,image/apng,*/*;q=0.8
4 > accept-encoding: gzip, deflate, br
4 > accept-language: en-US,en;q=0.9
4 > cache-control: max-age=0
4 > connection: keep-alive
4 > host: localhost:8080
4 > upgrade-insecure-requests: 1
4 > user-agent: Mozilla/5.0 (Windows NT 6.1; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/67.0.3396.79 Safari/537.36

Jun 13, 2018 5:27:46 PM org.glassfish.jersey.logging.LoggingInterceptor log
INFO: 4 * Server responded with a response on thread http-nio-8080-exec-3
4 < 200
4 < Content-Type: text/html
Helloworld !!!!
```
### Logging on the Client side
We can configure logging at client side similer as server side.
For example:
```java
protected static ClientConfig createClientConfig() {
	ClientConfig config = new ClientConfig();
	config.register(new LoggingFeature(Logger.getLogger(LoggingFeature.DEFAULT_LOGGER_NAME),
        Level.INFO, LoggingFeature.Verbosity.PAYLOAD_ANY, 10000));
	return config;
}

private static void getUsers() {
	Client client = ClientBuilder.newClient(createClientConfig());

	String entity = client.target("http://localhost:8080/jersey-crud-example/api").path("users")
			.request(MediaType.APPLICATION_JSON).header("some-header", "true").get(String.class);

	System.out.println(entity);
}
```
Output:

```
Jun 13, 2018 5:26:48 PM org.glassfish.jersey.logging.LoggingInterceptor log
INFO: 1 * Sending client request on thread main
1 > GET http://localhost:8080/jersey-logging-server-client-example/resources/users
1 > Accept: application/json
1 > some-header: true

Jun 13, 2018 5:26:48 PM org.glassfish.jersey.logging.LoggingInterceptor log
INFO: 1 * Client response received on thread main
1 < 200
1 < Content-Length: 144
1 < Content-Type: application/json
1 < Date: Wed, 13 Jun 2018 11:56:48 GMT
[{"email":"demo@gmail.com","id":100,"name":"A"},{"email":"demo1@gmail.com","id":101,"name":"B"},{"email":"demo2@gmail.com","id":102,"name":"C"}]

[{"email":"demo@gmail.com","id":100,"name":"A"},{"email":"demo1@gmail.com","id":101,"name":"B"},{"email":"demo2@gmail.com","id":102,"name":"C"}]
```