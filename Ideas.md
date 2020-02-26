The goal here is to have a central page where we can collect ideas that would be interesting to explore for Zeebe. Essentially a collection of topics that are relevant to Zeebe and its development - ranging from feature ideas, development process proposals, tooling changes, etc.

For each idea, there is a list of people interested in exploring it - this does not mean they have to work on it, but simply a way to show interest. That way, for example, if you want to start a proof of concept about one of these ideas, you can contact that person as they may already have some preliminary ideas to share with you.

- [Distributed Tracing](#distributing-tracing)
- [Structured Logging](#structured-logging)
- [MicroMeter](#micrometer)
- [Loki](#loki)
- [Garden](#garden)
- [Telepresence](#telepresence)
- [Data Integrity Checks](#data-integrity-checks)
- [Quarkus](#quarkus)
- [Micronaut](#micronaut)
- [Different VM's and GC's](#different-vms-and-gcs)
- [Chaostoolkit extension](#chaostoolkit-extension)
- [RocksDB as Log](#rocksdb-as-log)
- [Google Cloud Profiler](#google-cloud-profiler)

## Distributed Tracing

> Interested in: @npepinpe

Distributed applications are notoriously more difficult to observe than their more centralized counterparts - tracing the lifetime of an entity (e.g. request) across 1, 5, or even 100 hops, increases the burden on the poor developer when it comes time to diagnose an issue - what caused this particular request to fail? to be slower? to be faster? to go through this service instead of that one?

By capturing context at various boundaries, we can propagate it across those same boundaries, allowing us to effectively capture the causal chain of events that make up the life of a single request through our distributed application.

While the main use case is to help the developers to diagnose issues (especially related to outliers), we can leverage the same tools for distributed profiling, inter-service dependency analysis, capacity planning, etc.

> Proof of concept: https://github.com/zeebe-io/zeebe/pull/3341

### Integration with Stackdriver
OpenCensus, having originated at Google, has much tighter integration with Stackdriver (and many Google projects, e.g. gRPC), which is a major plus when it comes to our development workflow. As the next official standard, OpenTelemetry, will provide bridge adapters for both OpenCensus and OpenTracing, it's definitely a strong point for us picking OpenCensus (i.e. no need for us to operate an external tracer, e.g. Jaeger).

One of the common complaints about OpenTracing is usually the poor UI/UX of its implementations (at least its FOSS implementations). Here's where Stackdriver can help us with its [Stackdriver Trace](https://cloud.google.com/trace) offering.

![Trace Overview](https://cloud.google.com/trace/images/cloud-trace-trace-list-20171108.png)
![Trace details](https://cloud.google.com/trace/images/trace_details_20171108.png)
![Trace Analysis Report](https://cloud.google.com/trace/images/cloud-trace-trace-analysis-report-density-20171108.png)

### Links
- [Monitoring in the Time of Cloud Native](https://medium.com/@copyconstruct/monitoring-in-the-time-of-cloud-native-c87c7a5bfa3e)
- [Distributed Tracing Microservices](https://www.infoq.com/articles/distributed-tracing-microservices/)
- [Distributed Tracing: we've been doing it wrong](https://medium.com/@copyconstruct/distributed-tracing-weve-been-doing-it-wrong-39fc92a857df?_branch_match_id=685410279591068996)
- [OpenCensus](https://opencensus.io)
- [OpenTracing](https://opentracing.io)
- [OpenTelemetry](https://opentelemetry.io/)

## Structured Logging

> Interested in: @npepinpe

### Integration with Stackdriver
## [MicroMeter](https://micrometer.io)

> Interested in: @npepinpe

### Integration with Stackdriver
## [Loki](https://grafana.com/oss/loki/)

> Interested in: @npepinpe

## [Garden](https://garden.io)

> Interested in: @npepinpe

## [Telepresence](https://www.telepresence.io/)

> Interested in: @npepinpe

## Data integrity checks 

Zeebe currently only performs very basic integrity checks when starting up - it will scan the log and compare the checksum of each entry to the real checksum. This detects data corruption, but does not detect bugs such as inconsistent log ordering, for example. It would be interesting to add more integrity checks - ideally without slowing down the runtime cost (start up cost is probably okay-ish to increase).

> Interested in: @npepinpe , @zelldon

## Akka

> Interested in: @npepinpe , @zelldon

### Links
- [High performance Akka](https://qconlondon.com/london2018/system/files/presentation-slides/high-performance-akka.pdf): take away is that it's possible to use Aeron as transport for Akka :fire: 

## [Quarkus](https://quarkus.io/)

> Interested in: @zelldon

> Quarkus tailors your application for GraalVM and HotSpot. Amazingly fast boot time, incredibly low RSS memory > (not just heap size!) offering near instant scale up and high density memory utilization in container orchestration platforms like Kubernetes. We use a technique we call compile time boot

## [Micronaut](https://micronaut.io/)

> A modern, JVM-based, full-stack framework for building modular, easily testable microservice and serverless applications.

> Interested in: @zelldon, @npepinpe


## Different VM's and GC's

Would like to test out different VM's like Graal and GC's like Zulu etc.

> Interested in: @zelldon

## [ChaosToolkit Extension](https://chaostoolkit.org/extensions/)

Build a extension/plugin to chaos test Zeebe easier.

> Interested in: @zelldon

## [RocksDB as Log]

> Interested in: @npepinpe

The motivation here is that many existing Raft implementation delegate management of the persistent log storage to [RocksDB](https://en.wikipedia.org/wiki/RocksDB) or [LMDB](https://en.wikipedia.org/wiki/Lightning_Memory-Mapped_Database). I have a hunch that they will both perform much better than our current journal, and will most likely be more stable, so I would like to test them out.

## [Google Cloud Profiler](https://cloud.google.com/profiler/docs/profiling-java)

> Interested in: @npepinpe

It seems it's possible to profile distributed applications (to what extent?) using Google Cloud Profiler. It would be interesting to get more knowledge in this area.