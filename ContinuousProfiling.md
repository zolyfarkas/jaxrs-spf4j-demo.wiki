# Continuous profiling + Execution Contexts

<!-- vscode-markdown-toc -->
* 1. [History and evolution](#Historyandevolution)
* 2. [Example in action](#Exampleinaction)
* 3. [Actuator endpoint](#Actuatorendpoint)
* 4. [spf4j-ui](#spf4j-ui)
* 5. [Profiling fast requests](#Profilingfastrequests)

<!-- vscode-markdown-toc-config
	numbering=true
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->

##  1. <a name='Historyandevolution'></a>History and evolution

[Continuous profiling](https://ai.google/research/pubs/pub36575) and [distributed tracing](https://ai.google/research/pubs/pub36356) are common techniques being used in modern systems to identify performance issues.

The original purpose for the [spf4j](http://www.spf4j.org) library was continuous profiling with flame graph visualization. Additionally the spf4j library grew to include [low overhead metrics api](http://www.spf4j.org/metrics.html) and various other components needed to make systems more realiable and more performant: [test log backend](http://www.spf4j.org/spf4j-slf4j-test/index.html), [thread pool](https://github.com/zolyfarkas/spf4j/blob/master/spf4j-core/src/main/java/org/spf4j/concurrent/LifoThreadPoolExecutorSQP.java), [jdbc semaphore](https://github.com/zolyfarkas/spf4j/blob/master/spf4j-core/src/main/java/org/spf4j/concurrent/jdbc/JdbcSemaphore.java), [jmx](https://github.com/zolyfarkas/spf4j/blob/master/spf4j-core/src/main/java/org/spf4j/jmx/JmxExport.java), [csv](https://github.com/zolyfarkas/spf4j/blob/master/spf4j-core/src/main/java/org/spf4j/io/csv/CharSeparatedValues.java), etc...

One of the abstractions added to the library is the ExecutionContext. The first requirement that the ExecutionContext resolved, was timeout propagation. Next the execution context evolved into a bag of various execution related "things", like logs, tracing information, stack samples....

The addition of stack samples to the execution context came from the desire to answer the question "why did this outlier take 10s to execute?".

When a request executes outside of its SLA (let's say 50% of the timeout value) the request execution framework can materialize to a log file the stack samples attributed to this particular request.

##  2. <a name='Exampleinaction'></a>Example in action

To show an example, I created a simple [demo project](https://github.com/zolyfarkas/jaxrs-spf4j-demo) running in GKE and a simulated [slow request](https://demo.spf4j.org/helloResource/slowHello?time=7&_request-id=slowExampleId&_request-timeout=10%20S)(follow the link to simulate it and have some data to look at bellow).

After invoking this Endpoint and have at least a slow request, you can go and retrieve the profile data from the [logs endpoint](https://demo.spf4j.org/logs/cluster?_Accept=application/json&filter=log.trId%3D%3D%22slowExampleId%22%20and%20log.stackSamples.length%20!=%200).

And visualize where the time is being spent via:

##  3. <a name='Actuatorendpoint'></a>Actuator endpoint

  [see](https://demo.spf4j.org/profiles/cluster/visualize/traces/slowExampleId) live flame graph visualization based on [d3-flame-graph](https://github.com/spiermar/d3-flame-graph) (do not forget to simulate the [slow request](https://demo.spf4j.org/helloResource/slowHello?time=7&_request-id=slowExampleId&_request-timeout=10%20S) first)

  ![images](images/reqProfile.png "Slow request profile")

##  4. <a name='spf4j-ui'></a>spf4j-ui

  ![images](images/Spf4jLoadProfiles.png "Load profile data from logs")

  ![images](images/Spf4jGraphProfiles.png "Visualize profile data from logs")

As you can see, it is easy to see the sleep call that I used to simulate this slow request.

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
                      // group by for the sample aggregations.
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

##  5. <a name='Profilingfastrequests'></a>Profiling fast requests

For a detailed description on how can you do that [see](ContinuousProfiling2)

Notes:

* The profiling exhibits safe point bias

* Profiling overhead can be controled by configuring the sample time + thread sample limit.

* Each request will incur extra overhead of 2 concurrent map accesses (put + remove).

* No visibility into native stack.

* Time corelated GC activity should be inspected to reason about GC impact.

Join the discussion on: [![Gitter chat](https://badges.gitter.im/zolyfarkas/spf4j.png)](https://gitter.im/spf4j/Lobby)

Enjoy! Looking forward for any feedback!
