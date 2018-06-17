Jersey, reference implementation to develope RESTful web service based on the JAX-RS (JSR 311) specification.

In this guide, we show you how to develop a simple hello world REST web application with Jersey.

Technologies and Tools used in this article:

Jersey 2.27
JDK 1.8
Tomcat 8.5
Maven 3.0.3
Eclipse Neon

In this guide, we have used latest Jersey version 2.27 with JDK 8. Deployment of a JAX-RS application using **@ApplicationPath** with `Servlet 3.0` ( use `@ApplicationPath("resources")` annotation to configure **Jersey Servlet Container**).

### Maven web application project

Let's create a standard Maven web project structure.
```
mvn archetype:generate -DgroupId=com.javadevelopersguide.jersey -DartifactId=jersey-helloworld-example -DarchetypeArtifactId=maven-archetype-webapp -DinteractiveMode=false
```

To support Eclipse, use Maven command :
```
mvn eclipse:eclipse -Dwtpversion=2.0
```
### Project Packaging Structure
In a typical Jersey application, the project packaging structure may look:

**Production**

* src/main/java – Java Source code packages and classes
* src/main/resources – NON-Java Resources, such as property files and Spring configuration
* src/main/webapp - deployment descriptor(web.xml), WEB-INF, JSP views under WEB-INF folder, static resources.

**Test**

* src/test/java – Test Source code packages and classes
* src/test/resources – NON-Java Resources, such as property files and Spring configuration

```
── pom.xml
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── javadevelopersguide
    │   │           └── jersey
    │   │               └── resources
    │   │               |    └── HelloWorldResource.java
    |   │               └── config
    |   │                   └── MyApplication.java
    │   ├── resources
    │   └── webapp
    │       ├── WEB-INF
    │       │   ├── classes
    │       │   └── web.xml
    └── test
        ├── java
        │   └── com
        │       └── javadevelopersguide
        │           └── jersey
        │               └── resources
        │                   └── HelloWorldResourceTest.java
        └── resources
```
### Update Jersey dependencies in pom.xml file

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.javadevelopersguide.jersey</groupId>
  <artifactId>jersey-helloworld-example</artifactId>
  <packaging>war</packaging>
  <version>0.0.1-SNAPSHOT</version>
  <name>jersey-helloworld-example Maven Webapp</name>
  <url>http://maven.apache.org</url>
  
  <dependencies>

		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>javax.servlet-api</artifactId>
			<version>3.1.0</version>
			<scope>provided</scope>
		</dependency>

		<dependency>
			<groupId>org.glassfish.jersey.core</groupId>
			<artifactId>jersey-server</artifactId>
			<version>2.7</version>
		</dependency>
		<dependency>
			<groupId>org.glassfish.jersey.containers</groupId>
			<artifactId>jersey-container-servlet</artifactId>
			<version>2.7</version>
		</dependency>
	</dependencies>
	<build>
		<finalName>jersey-helloworld-example</finalName>
		<plugins>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-war-plugin</artifactId>
				<configuration>
					<failOnMissingWebXml>false</failOnMissingWebXml>
				</configuration>
			</plugin>
			<plugin>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>2.0.2</version>
				<configuration>
					<source>1.8</source>
					<target>1.8</target>
				</configuration>
			</plugin>
			<plugin>
				<groupId>org.apache.tomcat.maven</groupId>
				<artifactId>tomcat7-maven-plugin</artifactId>
				<version>2.2</version>
			</plugin>
		</plugins>
	</build>
	
</project>
```
### Rest Resource class
```java
package com.javadevelopersguide.jersey.helloworld;

import javax.ws.rs.GET;

import javax.ws.rs.Path;

@Path("/")
public class HelloWorldResource {

	@GET
	@Path("helloworld")
	public String helloworld(){
		return "Helloworld !!!!";
	}
}
```
### Descriptor-less deployment Configuration

Here are multiple deployment options in the `Servlet 3.0` container for a `JAX-RS` application defined by implementing a custom **Application** subclass. For simple deployments, no `web.xml` is necessary at all. Instead, an `@ApplicationPath` annotation can be used to annotate the custom Application subclass and define the base application URI for all JAX-RS resources configured in the application:

```java
package com.javadevelopersguide.jersey.config;

import javax.ws.rs.ApplicationPath;

import org.glassfish.jersey.server.ResourceConfig;

@ApplicationPath("resources")
public class MyApplication extends ResourceConfig {
	public MyApplication() {
		// if there are more than two packanges then separate them with semicolon
		// exmaple : packages("org.foo.rest;org.bar.rest");
		packages("com.javadevelopersguide.jersey.resources");
	}
}
```





