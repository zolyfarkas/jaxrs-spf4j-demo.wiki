# Continuous profiling part 2, making fast requests even faster

As seen [at](ContinuousProfiling), using the spf4j profiler, you can materialize the request attributed samples to your log file and visaulize it easily. For fast requests you most likely will not have a statistically meaningful amount of samples. For this case the spf4j profiler will aggregate together all samples, and allows for custom groupings.

When initializing the profiler in your app, in my example we group the samples by the HTTP method:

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

When deploying your app with the [profiler actuator](https://github.com/zolyfarkas/spf4j-jaxrs/tree/master/spf4j-jaxrs-actuator-cluster) your app will be able to serve it's profiling information.

You can [see](https://demo.spf4j.org/profiles/cluster/groups) what profiling aggregation groups you have, you can see the profile [raw data](https://demo.spf4j.org/profiles/cluster/groups/GET), and ultimately [visualize](https://demo.spf4j.org/profiles/cluster/visualize/groups/GET) the data.

Join the discussion on [![Gitter chat](https://badges.gitter.im/zolyfarkas/spf4j.png)](https://gitter.im/spf4j/Lobby)

Enjoy.
