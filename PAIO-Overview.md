### 1. Introduction

PAIO is a general-purpose Software-Defined Storage (SDS) framework that enables system designers to build custom-made data plane stages.
It is a C++ library that can be used to orchestrate how I/O requests flow across different layers of the I/O stack.
For example, perform I/O scheduling, rate limiting, encryption, compression, caching, and more.

Rather than implementing layer-specific and isolated I/O optimizations at the internals of each system, PAIO follows a different approach by decoupling these optimizations into two planes of functionality - control and data.
At the data plane (PAIO), users implement custom I/O logic to apply over requests to meet a given objective. Such logic can be simple data transformations such as encryption and compression, to more complex mechanisms such as token-buckets, I/O schedulers, and load balancers.
At the control plane, users define how requests should be handled and which I/O mechanisms to apply through policies.

### 2. High-level architecture

PAIO's high-level architecture consists of data planes stages and an external control plane. 
Its design targets the workflows of any given point of the I/O stack. 
To orchestrate these, stages are embedded within layers to intercept requests and enforce user-defined policies.

<p align="center">
  <img src="https://rgmacedo.github.io/files/2021/arxiv21-paio/figures/paio-design.svg" />
</p>

PAIO is organized in four main components.

**Instance interface.**
An instance interface bridges the targeted layer and the data plane stage. 
It intercepts all requests that are destined to the next layer and generates a per-request context object that contains all request’s classifiers. 
Both request and context object are then submitted to the data plane stage.

**Differentiation module.**
A differentiation module classifies and differentiates requests based on their context object. 
Requests can be differentiated at different levels of granularity, being then dispatched to the correct channel to be enforced. 

**Enforcement module.**
An enforcement module is responsible for enforcing policies over requests and is organized with several channels and enforcement objects.
For each request, the channel selects the enforcement object to employ its I/O mechanism. 
After being enforced, requests are returned to the original data path and submitted to the next I/O layer.

**Control interface.**
PAIO exposes a control interface that allows the SDS control plane to orchestrate the stage lifecycle, such as creating channels and enforcement objects, propagating new enforcement rules, and collecting I/O statistics. 
Exposing such a control interface allows PAIO stages to be managed by existing SDS control planes.

**Control plane.**
An external control plane orchestrates each stage to cope with user-defined policies. 
It communicates with the data plane through PAIO's control interface to: submit rules, either for internal management, differentiation, or fine-tuning enforcement objects; and monitoring, to keep track with the stage's performance and ensure that all policies are met.


### 3. Integration with layers

Communication between a layer and a stage is made through the `PaioInstance` interface, that establishes the connection between workflows and PAIO's internal mechanisms. 
It provides several types of constructors, an `enforce_request` call that intercepts requests from the layer and forwards them, along the associated `context object`, to the stage, and a `build_context`call, that enables building `context` objects.
To select where requests should be intercepted, system designers need to instrument the layer's critical path that invokes the next layer's calls. 
For example, to orchestrate POSIX read operations of a given application, they need to be intercepted before being submitted to the file system. 
Here, the `context object` is generated and submitted alongside the request to the PAIO stage through `enforce`. 
After enforcing the request, the original data path execution is resumed.

```cpp
// constructors
PaioInstance ();
PaioInstance (std::shared_ptr<PaioStage> paio_stage_ptr);
PaioInstance (std::shared_ptr<PaioStage> paio_stage_ptr, const long& workflow_id);
PaioInstance (std::shared_ptr<PaioStage> paio_stage_ptr, const long& workflow_id, const int& operation_type, const int& operation_context);
~PaioInstance ();

// method for creating Context objects
Context build_context_object (const long& workflow_id, const int& operation_type, const int& operation_context, const uint64_t& operation_size, const int& total_operations);

// methods for enforcing requests
void enforce_request (const Context& context, Result& result);
void enforce_request (const Context& context, const void* buffer, const ssize_t& size, Result& result);
```

#### Instance interfaces
PAIO implements several interfaces to ease the integration with different I/O layers.
Currently, it provides:
* `PaioInstance` provides the main interface for integrating PAIO in an I/O layer. See 
* `PosixLayer` provides a PAIO-enabled POSIX interface. For each POSIX call, it provides two variations: the original POSIX header, where the `context object` and the `enforce_request` call are made transparently; and a PAIO-POSIX header that extends the original header by introducing `const Context&` as an additional argument, which defines the `context object` to be used.
* `KvsLayer` provides a PAIO-enabled Key-Value Store interface. Similarly to `PosixInterface`, for each KVS call, it provides two variations: the original KVS header and the PAIO-KVS one.


#### Integrating PAIO in a layer

PAIO is built as a C++ library to be easily embedded in existing I/O layers, including key-value stores (*e.g.*, RocksDB, LevelDB, Deep Learning frameworks (*e.g.*, TensorFlow), file systems (*e.g.*, HDFS, QFS), and more.
To integrate PAIO in a layer, we first need to create a PAIO data plane stage (`PaioStage`) and an interface (`PaioInstance`, `PosixLayer`, `KvsLayer`) to establish the communication between the data plane stage and the layer itself.
After that, for each I/O request, we only need to build the `context object` and submit it to the respective instance interface to be enforced.

```cpp
PaioStage ();
PaioStage (int channels, const std::String& stage_identifier);
PaioStage (int channels, const std::string& stage_identifier, const std::string& housekeeping_rules, const std::string& differentiation_rules, const std::string& enforcement_rules); 
PaioStage (int channel, const std::string& stage_identifier, const CommunicationType& connection_type, const std::string& address, const int& port);
~PaioStage ();
```

#### Example of a PAIO integration
<b>1. Creating main objects</b>

First, we need to create a data plane stage, which contains all I/O mechanisms and rules to orchestrate the I/O requests, and an instance interface, that will intercept and forward the I/O requests to the PAIO stage.
Both objects need to be created inside the target layer.

```cpp
// create a PAIO data plane stage
std::shared_ptr<paio::PaioStage> stage { std::make_shared<paio::PaioStage> (channels, "example-paio-stage") };
// create the PosixLayer object
paio::PosixLayer posix_instance (stage);
// or create a simple PaioInstance object
paio::PaioInstance paio_instance (stage);
```

<b>2. Building context object</b>

Second, for each request we need to build a `context object`, which will define the classifiers that characterize the I/O requests, namely the workflow-id, the request type and context, the request size, and the total number of operations.

```cpp
// create object through the PaioInstance (or PosixInterface) interface
Context context_obj = 
        paio_instance.build_context_object (
                workflow_id, 
                static_cast<int> (PAIO_GENERAL::foreground), 
                static_cast<int> (PAIO_GENERAL::high_priority),
                static_cast<uint64_t> (operation_size),
                1
        );

// or simply create through the Context constructor
Context context_obj { 
        workflow_id, 
        static_cast<int> (PAIO_GENERAL::foreground), 
        static_cast<int> (PAIO_GENERAL::high_priority),
        static_cast<uint64_t> (operation_size),
        1 
};
```

<b>3a. Enforce requests through PaioInstance</b>

Depending on the policies and I/O mechanism to be employed, PAIO can enforce requests by only using `context objects`.
While data transformations are content-specific (*i.e.,* directly applicable over the request's content) such as encryption, compression, and deduplication, performance control mechanisms such as token-buckets and I/O schedulers, only require specific request's metadata to be enforced (*e.g.,* request type, size, priority).
As such, to avoid unnecessary overhead to the system execution, upon the submission of requests to the stage, PAIO allows for the request's content to be copied to the stage's execution path only when necessary.

<b>Enforcing without I/O content</b>

```cpp
// create Result object
Result result_obj {};

// use this call if the actual content is not needed
paio_instance.enforce_request (context_obj, result_obj);

ssize_t bytes_written = ::write (fd, buffer, buffer_size);
```

<b>Enforcing with I/O content</b>

```cpp
// create Result object
Result result_obj {};

// use this call if the enforcement will change the original I/O (encryption, compression, caching)
paio_instance.enforce_request (context_obj, buffer, size, result_obj);

// perform write request
ssize_t bytes_written = 0;
if (result_obj.get_result_status () == ResultStatus::success) {
    bytes_written = ::write (fd, result_obj.get_content (), result_obj.get_content_size ());
} else {
    bytes_written = ::write (fd, buffer, size); 
}
```

<b>3c. Enforce requests through the PosixLayer</b>

```cpp
// repalce POSIX write request for the PAIO-enabled one
// ssize_t bytes_written = ::write (fd, buffer, size); 

// enforce request through the regular POSIX write call
ssize_t bytes_written = posix_instance.write (fd, buffer, size);

// enforce request through the PAIO-based write call
ssize_t bytes_written = posix_instance.write (fd, buffer, size, context_obj);
```
