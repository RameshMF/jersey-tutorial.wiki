This post describes support for Bean Validation in Jersey in terms of the **needed dependencies**, **configuration**, **registration** and usage. 

Validation is a process of verifying that some data obey one or more pre-defined constraints. 

## 1. Bean Validation Dependencies
Bean Validation support in Jersey is provided as an extension module and needs to be mentioned explicitly in your pom.xml file (in case of using Maven):
```xml
<dependency>
    <groupId>org.glassfish.jersey.ext</groupId>
    <artifactId>jersey-bean-validation</artifactId>
    <version>2.27</version>
</dependency>
```
```
Important : This module depends directly on **Hibernate Validator** which provides a most commonly used implementation of the Bean Validation API spec.
```
If you want to use a different implementation of the Bean Validation API, use standard Maven mechanisms to exclude **Hibernate Validator** from the modules dependencies and add a dependency of your own.
```xml
<dependency>
    <groupId>org.glassfish.jersey.ext</groupId>
    <artifactId>jersey-bean-validation</artifactId>
    <version>2.27</version>
    <exclusions>
        <exclusion>
            <groupId>org.hibernate</groupId>
            <artifactId>hibernate-validator</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```
## 2. How to Enabling Bean Validation in Jersey
Jersey Bean Validation is one of the modules where you don't need to explicitly register it's Features (ValidationFeature) on the server as it's features are automatically discovered and registered when you add the jersey-bean-validation module to your classpath. There are three Jersey specific properties that could disable automatic discovery and registration of Jersey Bean Validation integration module:

* CommonProperties.FEATURE_AUTO_DISCOVERY_DISABLE

* ServerProperties.FEATURE_AUTO_DISCOVERY_DISABLE

* ServerProperties.BV_FEATURE_DISABLE

## 3. Configuring Bean Validation Support
There are two ways to configure Bean Validation Support.
*  there are few specific properties that affect Jersey behavior.
* there is ValidationConfig class that configures Validator used for validating resources in JAX-RS application.
### 1. To configure Jersey specific behaviour you can use the following properties.
```
ServerProperties.BV_DISABLE_VALIDATE_ON_EXECUTABLE_OVERRIDE_CHECK
ServerProperties.BV_SEND_ERROR_IN_RESPONSE
```
Example: Configuring Jersey specific properties for Bean Validation.
```java
new ResourceConfig()
    // Now you can expect validation errors to be sent to the client.
    .property(ServerProperties.BV_SEND_ERROR_IN_RESPONSE, true)
    // @ValidateOnExecution annotations on subclasses won't cause errors.
    .property(ServerProperties.BV_DISABLE_VALIDATE_ON_EXECUTABLE_OVERRIDE_CHECK, true)
    // Further configuration of ResourceConfig.
    .register( ... );
```
### 2. Using Custom ValidationConfig class that configures Validator
Example 18.2. Using ValidationConfig to configure Validator.
```java
/**
 * Custom configuration of validation. This configuration defines custom:
 * <ul>
 *     <li>ConstraintValidationFactory - so that validators are able to inject Jersey providers/resources.</li>
 *     <li>ParameterNameProvider - if method input parameters are invalid, this class returns actual parameter names
 *     instead of the default ones ({@code arg0, arg1, ..})</li>
 * </ul>
 */
public class ValidationConfigurationContextResolver implements ContextResolver<ValidationConfig> {
 
    @Context
    private ResourceContext resourceContext;
 
    @Override
    public ValidationConfig getContext(final Class<?> type) {
        final ValidationConfig config = new ValidationConfig();
        config.setConstraintValidatorFactory(resourceContext.getResource(InjectingConstraintValidatorFactory.class));
        config.setParameterNameProvider(new CustomParameterNameProvider());
        return config;
    }
 
    /**
     * See ContactCardTest#testAddInvalidContact.
     */
    private class CustomParameterNameProvider implements ParameterNameProvider {
 
        private final ParameterNameProvider nameProvider;
 
        public CustomParameterNameProvider() {
            nameProvider = Validation.byDefaultProvider().configure().getDefaultParameterNameProvider();
        }
 
        @Override
        public List<String> getParameterNames(final Constructor<?> constructor) {
            return nameProvider.getParameterNames(constructor);
        }
 
        @Override
        public List<String> getParameterNames(final Method method) {
            // See ContactCardTest#testAddInvalidContact.
            if ("addContact".equals(method.getName())) {
                return Arrays.asList("contact");
            }
            return nameProvider.getParameterNames(method);
        }
    }
}
```
Register this class in your app:
```java
final Application application = new ResourceConfig()
        // Validation.
        .register(ValidationConfigurationContextResolver.class)
        // Further configuration.
        .register( ... );
```
## 4. Validating JAX-RS resources and methods
JAX-RS specification states that constraint annotations are allowed in the same locations as the following annotations: @MatrixParam, @QueryParam, @PathParam, @CookieParam, @HeaderParam and @Context, except in class constructors and property setters.
### 4.1 Constraint Annotations
The JAX-RS Server API provides support for extracting request values and mapping them into Java fields, properties and parameters using annotations such as @HeaderParam, @QueryParam, etc. It also supports mapping of the request entity bodies into Java objects via non-annotated parameters (i.e., parameters without any JAX-RS annotations).

**Constraint annotations on input parameters**
```java
@Path("/")
class MyResourceClass {
 
    @POST
    @Consumes("application/x-www-form-urlencoded")
    public void registerUser(
            @NotNull @FormParam("firstName") String firstName,
            @NotNull @FormParam("lastName") String lastName,
            @Email @FormParam("email") String email) {
        ...
    }
}
```
The annotations **@NotNull** and **@Email** impose additional constraints on the form parameters **firstName**, **lastName ** and **email**. The **@NotNull** constraint is built-in to the Bean Validation API; the **@Email** constraint is assumed to be user defined and which will explained in further section.

**Constraint annotations on fields **

```java
@Path("/")
class MyResourceClass {
 
    @NotNull
    @FormParam("firstName")
    private String firstName;
 
    @NotNull
    @FormParam("lastName")
    private String lastName;
 
    private String email;
 
    @FormParam("email")
    public void setEmail(String email) {
        this.email = email;
    }
 
    @Email
    public String getEmail() {
        return email;
    }
 
    ...
}
```

**Constraint annotations on class**

```java
@Path("/")
@NonEmptyNames
class MyResourceClass {
 
    @NotNull
    @FormParam("firstName")
    private String firstName;
 
    @NotNull
    @FormParam("lastName")
    private String lastName;
 
    private String email;
 
    ...
}
```
Constraint annotations on resource classes are useful for defining cross-field and cross-property constraints.

### 4.2. Annotation constraints and Validators
Annotation constraints and validators are defined in accordance with the Bean Validation specification.

**Definition of a constraint annotation**

```java
@Target({ METHOD, FIELD, PARAMETER })
@Retention(RUNTIME)
@Constraint(validatedBy = EmailValidator.class)
public @interface Email {
 
    String message() default "{com.example.validation.constraints.email}";
 
    Class<?>[] groups() default {};
 
    Class<? extends Payload>[] payload() default {};
}
```

**Validator implementation**

```java
public class EmailValidator implements ConstraintValidator<Email, String> {
 
    public void initialize(Email email) {
        ...
    }
 
    public boolean isValid(String value, ConstraintValidatorContext context) {
        ...
    }
}
```
The @Constraint annotation must include a reference to the validator class that will be used to validate decorated values. The EmailValidator class must implement ConstraintValidator<Email, T> where T is the type of values being validated.


### 4.3. Entity Validation
Request entity bodies can be mapped to resource method parameters. There are two ways in which these entities can be validated. 
1. If the request entity is mapped to a Java bean whose class is decorated with Bean Validation annotations
2. validation can be enabled using **@Valid**.

Example:Entity validation
```java
@StandardUser
class User {
 
    @NotNull
    private String firstName;
 
    ...
}
 
@Path("/")
class MyResourceClass {
 
    @POST
    @Consumes("application/xml")
    public void registerUser(@Valid User user) {
        ...
    }
}
```
In this case, the validator associated with @StandardUser (as well as those for non-class level constraints like @NotNull) will be called to verify the request entity mapped to user.

Alternatively, a new annotation can be defined and used directly on the resource method parameter (Example 18.9, “Entity validation 2”).

Example: Entity validation 2

```java
@Path("/")
class MyResourceClass {
 
    @POST
    @Consumes("application/xml")
    public void registerUser(@PremiumUser User user) {
        ...
    }
}
```
In the example above, @PremiumUser rather than @StandardUser will be used to validate the request entity. These two ways in which validation of entities can be triggered can also be combined by including @Valid in the list of constraints. The presence of @Valid will trigger validation of all the constraint annotations decorating a Java bean class.

Response entity bodies returned from resource methods can be validated in a similar manner by annotating the resource method itself. To exemplify, assuming both @StandardUser and @PremiumUser are required to be checked before returning a user, the getUser method can be annotated as shown in Example 18.10, “Response entity validation”.

Example: Response entity validation

```java
@Path("/")
class MyResourceClass {
 
    @GET
    @Path("{id}")
    @Produces("application/xml")
    @Valid @PremiumUser
    public User getUser(@PathParam("id") String id) {
        User u = findUser(id);
        return u;
    }
 
    ...
}
```
Note that @PremiumUser is explicitly listed and @StandardUser is triggered by the presence of the @Valid annotation - see definition of User class earlier in this section.

## 5. @ValidateOnExecution
The special annotation **@ValidateOnExecution** can be used to selectively enable and disable validation. For example, you can enable validation on method getEmail.
Example: Validate getter on execution
```java
@Path("/")
class MyResourceClass {
 
    @Email
    @ValidateOnExecution
    public String getEmail() {
        return email;
    }
 
    ...
}
``` 