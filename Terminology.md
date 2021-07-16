**Channel.** A channel provides a stream-like abstraction through which requests flow.

**Classifiers.** A classifier is an element that characterizes a give requests. Classifiers include the *workflow id* (*e.g.,* thread-ID, atomic counter), *request type* (*e.g.,* read, open, put, get), *request size*, and the *request context* (*e.g.,* foreground task, background task).

**Context.** A context represents a metadata-like object that contains a set of elements/classifiers that characterize a request.

**Control plane.** The control plane is the control component of a Software-Defined Storage system. It is a logically centralized entity with system-wide visibility that enforces end-to-end policies in the I/O stack.

**Data plane stage.** The data plane represents the data component of a Software-Defined Storage system. It a is a multi-stage component distributed over the I/O stack, where each stage implements custom I/O logic to apply over requests, to meet a given policy. 

**Enforcement object.** An enforcement object is a self-container, single-purposed mechanism that contains custom I/O logic to apply over requests. Examples of such mechanisms can range from performance control and resource management such as token-buckets, I/O schedulers, and caches, to data transformations and data management, as compression, encryption, data prefetching and storage tiering. See [https://github.com/dsrhaslab/paio/wiki/Creating-enforcement-objects](https://github.com/dsrhaslab/paio/wiki/Creating-enforcement-objects).

**Rule.** A rule represents an action that updates the state of a data plane stage. Rules can be submitted by the control plane and are organized in three type --- housekeeping, differentiation, and enforcement rules. See [https://github.com/dsrhaslab/paio/wiki/Setting-up-rules](https://github.com/dsrhaslab/paio/wiki/Setting-up-rules).

**Workflow.** A workflow represents the connection between two I/O layers through where requests are transmitted.