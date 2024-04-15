# tags
- observing and monitoring
# logical target
SkyWalking provides observability capabilities for service(s), service instance(s), endpoint(s), process(s). 
- Service. Represents a set/group of workloads which provide the same behaviours for incoming requests. You can define the service name when you are using instrument agents or SDKs. SkyWalking can also use the name you define in platforms such as Istio. 
- Service Instance. Each individual workload in the Service group is known as an instance. Like pods in Kubernetes, it doesn’t need to be a single OS process, however, if you are using instrument agents, an instance is a real OS process.
- Endpoint. A path in a service for incoming requests, such as an HTTP URI path or a gRPC service class + method signature.
- Process. An operating system process. In some scenarios, a Service Instance is not a process, such as a pod Kubernetes could contain multiple processes. 


# instrument agents
First, like traditional approaches, SkyWalking provides auto instrument agents for services, 
# service mesh receiver
SkyWalking’s service mesh receiver allows SkyWalking to receive telemetry data from service mesh frameworks


# integrate
1. Other distributed tracing using SkyWalking native agents and SDKs with Zipkin, Jaeger and OpenCensus. 
2. Other metrics systems, such as Prometheus, Sleuth(Micrometer), OpenTelemetry.

# logical components
SkyWalking is logically split into four parts: Probes, Platform backend, Storage and UI. 
- Probes collect telemetry data, including metrics, traces, logs and events in various formats (SkyWalking, Zipkin, OpenTelemetry, Prometheus, Zabbix, etc.)
- Platform backend supports data aggregation, analysis and streaming process covers traces, metrics, logs and events. Work as Aggregator Role, Receiver Role or both.
- Storage houses SkyWalking data through an open/plugable interface. You can choose an existing implementation, such as ElasticSearch, H2, MySQL, TiDB, BanyanDB, or implement your own.
- UI is a highly customizable web-based interface allowing SkyWalking end users to visualize and manage SkyWalking data.