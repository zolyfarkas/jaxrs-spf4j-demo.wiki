# Another Actuator for JAX-RS

Although some [articles](https://dzone.com/articles/7-reasons-i-do-not-use-jax-rs-in-spring-boot-web-a) suggest that acutator is available only with Spring REST, this is not accurate.

Not only you can go the way of Eclipse microprofiles, and have health, metrics, etc readily available in you application, it is trivial to build your own using JAX-RS, and this article will provide you an example for an actuator with the folowing endpoints:

* /info - to serve basic informations about your application.
* /logs - to serve you application logs.
* /health - to serve your app health status.
* /apiBrowser - to brose you api.
* /jmx - a REST-ful adapter to your app JMX api.

What is special about all of the above?

* json and binary support on all rest endpoints. (depending on your Accept header)
* all enpoints are cluster aware. (you can see ann agregated view of all your logs for all the nodes, access JMX from all your nodes, health with cluster level health checks...)

## Getting started

Add the following dependencies to your application:

```xml
    <dependency>
      <groupId>org.spf4j</groupId>
      <artifactId>spf4j-jaxrs-actuator</artifactId>
      <version>LATEST</version>
    </dependency>
    <dependency> <!-- the cluster functionality (/logs/cluster, /health/cluster, etc...)-->
      <groupId>org.spf4j</groupId>
      <artifactId>spf4j-jaxrs-actuator-cluster</artifactId>
      <version>LATEST</version>
    </dependency>  
```

add org.spf4j.actuator;org.spf4j.actuator.cluster to:

jersey.config.server.provider.packages = ...,org.spf4j.actuator;org.spf4j.actuator.cluster,...

and amke sure the necessary inputs and configs are available for contructing the actuators. (Cluste, Spf4jClient, ...)

A full example app you can find [at](https://github.com/zolyfarkas/jaxrs-spf4j-demo).

## The features

### [The apiBrowser](http://demo.spf4j.org/apiBrowser)

  This endpoint serves you the swagger UI, and allows you to see the documentation of your application endpoints along with your actuatero enpoints.

### [The logs endpoint](http://demo.spf4j.org/logs/cluster)

  The logs of your app have never been so easy to access. aggregated across the cluster filterable, all without a log aggregator. Reducing the data movement in your system will make your system more scalable and more performant.

  







