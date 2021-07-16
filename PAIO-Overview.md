### 1. Introduction


### 2. High-level architecture

PAIO's high-level architecture consists of data planes stages and an external control plane. 
Its design targets the workflows of any given point of the I/O stack. 
To orchestrate these, stages are embedded within layers to intercept requests and enforce user-defined policies.

<p align="center">
  <img src="https://rgmacedo.github.io/files/2021/arxiv21-paio/figures/paio-design.svg" />
</p>

PAIO is organized in four main components.

**Instance interface.**
An instance interface bridges the targeted layer (App3) and the data plane stage. 
It intercepts all requests that are destined to the next layer (App3 to File System) and generates a per-request context object that contains all request’s classifiers. 
Both request and context object are then submitted to the data plane stage.

**Differentiation module.**
A differentiation module classifies and differentiates requests based on their context object. 
Requests can be differentiated at different levels of granularity, being then dispatched to the correct channel to be enforced. 

**Enforcement module.**
An enforcement module is responsible for enforcing policies over requests and is organized with several channels and enforcement objects.
Foreach request, the channel selects the enforcement object to employ its I/O mechanism. 
After being enforced, requests are returned to the original data path and submitted to the next I/O layer (File System).

**Control interface.**
PAIO exposes a control interface that allows the SDS control plane to orchestrate the stage lifecycle, such as creating channels and enforcement objects, propagating new enforcement rules, and collecting I/O statistics. 
Exposing such a control interface allows PAIO stages to be managed by existing SDS control planes.

**Control plane.**
An external control plane orchestrates each stage to cope with user-defined policies. 
It communicates with the data plane through PAIO's control interface to: submit rules, either for internal management, differentiation, or fine-tuning enforcement objects; and monitoring, to keep track with the stage's performance and ensure that all policies are met.


### 3. Integration with layers


### 4. Test