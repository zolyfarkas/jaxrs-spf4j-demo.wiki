# Continuous profiling + Execution Contexts

Continuous profiling([see](https://ai.google/research/pubs/pub36575)) and distributed tracing([see](https://ai.google/research/pubs/pub36356)) are a common technique being used in modern systems to identify performance issues.

The first component in the [spf4j](http://www.spf4j.org) library was stack sampling based continuous profiling with flame graph visualization. This componenet was continuously improved over the years and was used to find out performance issues within numerous systems.

The spf4j slibrary slowly added varios utilities that one would tipically need to resolve problems when building distributed java applications. One of the abstractions added to the library is the ExecutionContext. The first requirement that the ExecutionContext resolved was timeout propagation. next the ecetion context evolved into a bag of various execution related abstactions like logs, tracing information and finally stack samples.

The addition of stack samples to the execution context came from the desire to answer the question "why did this request take 20s to execute?"

When a request executes outside of its SLA (let's say 50% of the timeout value) the request execution framework can materialize to a log file the stack samples attributed to the particalur request.

To show an example, I created a simple [demo project](https://github.com/zolyfarkas/jaxrs-spf4j-demo) running in GKE and a simulated [slow request](https://demo.spf4j.org/apiBrowser/index.html#/default/slowHello).

After invoking this Endpoint, you can go and retrieve the profile data from the logFiles endpoints like:

  ![images](images/Spf4jLoadProfiles.png "Load profile data from logs")

And see where the time is being spent.

  ![images](images/Spf4jGraphProfiles.png "Visualize profile data from logs")

As you can see you will be able to see the pesky sleep call that makes this  request slow.

This is how the profiling works:

![images](images/ContextCorelatedProfiling.svg "Context correlated profiling")

For REST invocations, the servlet filter implementing ExecutionContext start/stop + logging is [at](https://github.com/zolyfarkas/spf4j-jaxrs/blob/master/spf4j-jaxrs-server/src/main/java/org/spf4j/servlet/ExecutionContextFilter.java#L390)

To enable ExecutionContext corelated profiling all you need to do is:

```java
    // Enable Continuous profiling aware ExecutionContext
    System.setProperty("spf4j.execContext.tlAttacherClass", ProfilingTLAttacher.class.getName());
    System.setProperty("spf4j.execContext.factoryClass", ProfiledExecutionContextFactory.class.getName());
    Sampler sampler = new Sampler(Integer.getInteger("app.profiler.sampleTimeMillis", 10),
            (t) -> new TracingExecutionContexSampler(contextFactory::getCurrentThreadContexts,
                    (ctx) -> {
                      // groub by for the sample aggregations.
                      // profiles will be aggregated across the HTTP method of the request.
                      // There will be a ssdump3 file with samples broken down by http method.
                      String name = ctx.getName();
                      if (name.startsWith("GET")) {
                        return "GET";
                      } else if (ctx.getName().startsWith("POST")) {
                        return "POST";
                      } else {
                        return "OTHER";
                      }
                    }));
    sampler.start();
```

Notes:

* The profiling exhibits safe point bias

* Profiling overhead can be controled by configuring the sample time + thread sample limit.

* Each request will incur extra overhead of 2 concurrent map accesses (put + remove).

* No visibility into native stack.

Enjoy! Looking forward for any feedback!
