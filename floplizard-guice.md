## Guice integration and support for Dropwizard

### Maven coordinates

Add the following XML fragment to the dependencies section in the project POM.

```xml
<dependency>
    <groupId>com.floplizard</groupId>
    <artifactId>floplizard-guice</artifactId>
    <version>1.0</version>
</dependency>
```

For other build systems (Gradle etc.) use the same coordinates in the respective syntax.

### Features

* Supports injection of `Environment` and server configuration
* Supports injection of all Jersey related bindings (`WebApplication`, `Providers`, `FeaturesAndProperties`, `MessageBodyWorkers`, `ExceptionMapperContext`, `HttpContext`, `UriInfo`, `ExtendedUriInfo`, `HttpRequestContext`, `HttpHeaders`, `Request`, `SecurityContext`, `HttpResponseContext`, `ResourceContext`)
* Supports binding `Managed`, `Task`, `Healthcheck` and `ServerLifecycle` objects and automatic binding into the Dropwizard framework
* Supports binding of Jersey `ContainerRequestFilter`, `ContainerResponseFilter` and `ResourceFilterFactory` instances and automatic integration into the Dropwizard jersey instance.
* Provider inject the Dropwizard configured ObjectMapper safely.
* Dropwizard aware module to access Environment and Configuration at binding time.

### Using Guice with Dropwizard

Guice is integrated as a Dropwizard bundle. Guice binding happens during `ConfiguredBundle<T>#run(T configuration, Environment environment)` call. Guice injection is *NOT* available during bundle initialization.

Add guice support to the application:

```java
@Override
public void initialize(final Bootstrap<AppConfiguration> bootstrap) {
  final GuiceBundle<AppConfiguration> guiceBundle = 
      GuiceBundle.defaultBuilder(AppConfiguration.class)
          .modules(...)
          .build();

  bootstrap.addBundle(guiceBundle);
}
```


