PAIO has different configuration options for defining the internal state of the data plane stage, including communication, default rules, channel specification, and more.

***

**option_default_communication_type:**
Defines the default communication type to be used.
The available communication type are specified in the `CommunicationType` enum.
* `CommunicationType::NONE` the data plane stage executes without connecting to the control plane;
* `CommunicationType::UNIX` the data plane stage communicates with the control plane through UNIX Domain Sockets;
* `CommunicationType::INET` the data plane stage communicates with the control plane through TCP sockets;
* `CommunicationType::GRPC` the data plane stage communicates with the control plane through Google's Remote Procedure Calls framework (gRPC).

```cpp
const CommunicationType option_default_communication_type = CommunicationType::NONE;
```

***

**option_default_debug_log:**
Defines the default debug logging option.
If enabled (`true`), `Logging::log_debug` messages will be written to `stdout`(or to a logging file); if disabled (`false`), no debug messages will be written.
It is recommended to use this option under preliminary experiments or for debugging purposes.
Do not use it under production environments.

```cpp
const bool option_default_logging = false;
```

***

**option_default_housekeeping_rules_file_path:**
Defines the path to the default `HousekeepingRule` file. 
The default `HousekeepingRule`s will be inserted and enforced at system creation.

```cpp
const boost::filesystem::path option_default_housekeeping_rules_file_path = /path/to/paio/files/default_housekeeping_rules_file;
```

**option_default_differentiation_rules_file_path:**
Defines the path to the default `DifferentiationRule`s file. 
The default `DifferentiationRule`s will be inserted at system creation, after the enforcement of `HousekeepingRule`s.

```cpp
const boost::filesystem::path option_default_differentiation_rules_file_path = /path/to/paio/files/default_differentiation_rules_file;
```

**option_default_enforcement_rules_file_path:**
Defines the path to the default `EnforcementRule`s file. 
The default `EnforcementRule`s will be enforced at system creation, after the enforcement of `HousekeepingRule`s.

```cpp
const boost::filesystem::path option_default_enforcement_rules_file_path = /path/to/paio/files/default_enforcement_rules_file;
```

***

**option_default_socket_name:** 
Defines the default socket name to be used in UNIX Domain Socket communications. 
It provides the full path of the socket file to be used.

```cpp
const std::string option_default_socket_name = "/tmp/9Lq7BNBnBycd6nxy.socket";
```

***

**option_default_address:** 
Defines the default address to be used in TCP-based communications.

```cpp
const std::string option_default_address = "127.0.0.1";
```

***

**option_default_port:** 
Defines the default port to be used in TCP-based communications.

```cpp
const int option_default_port = 12345;
```

***

**option_execute_rule_on_receive:** 
Defines if rules (Housekeeping, Differentiation, Enforcement) are executed after being received from the control plane, or if they should be placed on their respective table to be enforced at a later point.

```cpp
const bool option_execute_rule_on_receive = true;
```

***

**option_default_hashing_algorithm:** 
Default hashing scheme to be used in I/O differentiation, namely channel and enforcement object differentiation.

```cpp
const HashingScheme option_default_hashing_algorithm = HashingScheme::MurmurHash_x86_32;
```

***

**option_default_channel_mode:** 
Defines the default operation mode of channel to be used.

* `ChannelMode::fast_path` channels operate in synchronous fashion, where the thread that receives the request traverses all PAIO mechanisms to enforce the request (receive, differentiation, enforcement, response);
* `ChannelMode::queueing` channels operate in a queue-based fashion, where the thread that receives the request emplaces it in a submission queue and waits for the request to be ready in a completion queue; the request is processed in background by a worker thread.

```cpp
const ChannelMode option_default_channel_mode = ChannelMode::fast_path;
```

***

**option_default_channel_differentiation_workflow:** 
Defines if the workflow I/O classifier should be considered for channel selection, and the respective classification and differentiation of I/O requests.

```cpp
const bool option_default_channel_differentiation_workflow = true;
```

***

**option_default_channel_differentiation_operation_type:** 
Defines if the operation type I/O classifier should be considered for channel selection, and the respective classification and differentiation of I/O requests.

```cpp
const bool option_default_channel_differentiation_operation_type = false;
```

***

**option_default_channel_differentiation_operation_context:** 
Defines if the operation context I/O classifier should be considered for channel selection, and the respective classification and differentiation of I/O requests.

```cpp
const bool option_default_channel_differentiation_operation_context = false;
```

***

**option_default_enforcement_object_differentiation_operation_type:** 
Defines if the operation type I/O classifier should be considered for EnforcementObject selection, and the respective classification and differentiation of I/O requests.

```cpp
const bool option_default_enforcement_object_differentiation_operation_type = true;
```

***

**option_default_enforcement_object_differentiation_operation_context:** 
Defines if the operation type I/O classifier should be considered for EnforcementObject selection, and the respective classification and differentiation of I/O requests.

```cpp
const bool option_default_enforcement_object_differentiation_operation_context = true;
```

***

**option_default_channel_thread_pool_size:** 
Defines the size of the channel's thread pool to dequeue when operating in `ChannelMode::Queueing`.
It is recommended to divide the `std::thread::hardware_concurrency()` by the number of existing channels in the data plane stage.

```cpp
const int option_default_channel_thread_pool_size = 4;
```

***

**option_default_channel_statistic_collection:** 
Enable/disable I/O statistics collection at channels.

```cpp
const bool option_default_channel_statistic_collection = true;
```

***

**option_default_object_statistic_collection:** 
Enable/disable I/O statistic collection at EnforcementObjects.

```cpp
const bool option_default_object_statistic_collection = false;
```

***

**option_default_statistic_metric:** 
Defines the metric to be used on statistic collection. 
* `StatisticMetric::counter` simple counter; on statistic retrieval just presents the value as is;
* StatisticMetric::throughput` throughput counter; on statistic retrieval, each entry value is divided by a time point (and can represent IOPS, bandwidth, ...).

```cpp
const StatisticMetric option_default_statistic_metric = StatisticMetric::counter;
```

***

**option_default_statistic_classifier:** 
Defines the I/O classifier of which statistics should be collected. 
In case of `ClassifierType::operation_type`, statistics will be collected based on the operation type classifier, namely `read`, `write`, `put`, `get`, etc.
In case of `ClassifierType::operation_context`, statistics will be collected based on the operation context classifier, namely `bg_flush`, `bg_compaction`, etc.

```cpp
const ClassifierType option_default_statistic_classifier = ClassifierType::operation_context;
```

***

**option_default_context_type:** 
Default operation context classifier type to be considered in I/O differentiation (e.g., context propagation, channel differentiation, and enforcement object differentiation).

```cpp
const ContextType option_default_context_type = ContextType::LSM_KVS_DETAILED;
```
