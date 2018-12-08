This example demonstrates a simple Bean Validation (JSR-349) example with Jersey on the backend and AngularJs on the frontend.

Note: There is no validation on the frontend side, every error displayed is recognized on the backend.

## Technologies and tools used
* Jersey Rest - 2.27
* IDE - Eclipse Noen
* Maven - 3.5.3
* JavaSE - 1.8
* MySQL - 8.0.13
* Tomcat - 8.5
* Angular JS
* Bootstrap CSS

Refer source code available on GitHub - bean-validation-webapp

## URL Mapping

The mapping of the URI path space is presented in the following table:

URI path                                                 |  Resource class        | HTTP methods        | Allowed values
-------------------------------------------------------- |  --------------------- | ------------------- | ----------------------------------
**_/api/contact_**                                       |  ContactCardResource   | GET, POST, DELETE   |
**_/api/contact/{id}_**                                  |  ContactCardResource   | GET, DELETE         | id - positive number
**_/api/contact/search/{searchType}?q={searchValue}_**   |  SearchResource        | GET                 | searchType - (name|phone|email) \searchValue - non empty string


Application is configured by using web.xml, which registers
[javax.ws.rs.core.Application](https://jax-rs-spec.java.net/nonav/2.0/apidocs/javax/ws/rs/core/Application.html)
descendant to get classes and singletons from it (see class
MyApplication). Bean Validation annotations are present on resource
classes (see ContactCardResource, SearchResource) as well as on the
domain class (see ContactCard).

## Running the Example
Once you Clone source code of this example from GitHub. There are three options to run this example:
1. This is a maven project so you can build it using following command:
```
mvn clean install
```
Once build will success then deploy it in external tomcat.

2. You can build from Eclipse IDE - Right click on project -> Run As -> Maven Build and enter below command in the wizard:
```
clean install
```
Once, build successful, then deploy this project in apache tomcat server 8.5.
3. You can use jetty maven plugin to build and run the example as follows:
```
mvn clean package jetty:run
```
 Once the application is up and running, type http://localhost:8080/jersey-helloworld-example/ link in a browser will show below output:

Output:
