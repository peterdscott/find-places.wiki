# Find Places Microservice

Find Places is a microservice, which returns venues near to a location specified by place name or latitude and longitude.

# Build Instructions
Build the search project in this repository, it is a Java 8 Spring Boot project built using Maven.

The project was created using the [Spring Initializer](https://start.spring.io). The “Web” and “Reactive Web” dependencies were selected.

The following dependencies were added to the pom (Project Object Model) created by the Spring Initializer:
* com.jayway.jsonpath, used for unmarshalling the JSON message received from Foursquare into the DTO (Data Transfer Object) returned to the service tier.
* net.sf.dozer, Dozer mapper used to map from the DTO returned by the Foursquare client to the internal format domain object used to return the venues response to the client of this microservice. 
* Wiremock (com.github.tomakehurst), used in the unit test class to simulate the external Foursquare venues service.


# Run Instructions

From a Terminal window (“command prompt” in Windows), execute the JAR:

```$java -jar <path>/search-0.0.1-SNAPSHOT.jar``` 

<*path*> is the path to the directory containing the JAR.

# Design Overview
An overview of the microservice implementation is shown below:
![](https://github.com/peterdscott/find-places/blob/master/images/overall-flow.png)



# Testing