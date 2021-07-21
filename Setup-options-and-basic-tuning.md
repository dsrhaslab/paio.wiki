simple description of the setup options and tuning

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

**option_default_differentiation_rules_file_path:**
Defines the path to the default `DifferentiationRule`s file. 
The default `DifferentiationRule`s will be inserted at system creation, after the enforcement of `HousekeepingRule`s.

**option_default_enforcement_rules_file_path:**
Defines the path to the default `EnforcementRule`s file. 
The default `EnforcementRule`s will be enforced at system creation, after the enforcement of `HousekeepingRule`s.

```cpp
const std::string option_default_housekeeping_rules_file_path = /path/to/paio/files/default_housekeeping_rules_file;
const std::string option_default_differentiation_rules_file_path = /path/to/paio/files/default_differentiation_rules_file;
const std::string option_default_enforcement_rules_file_path = /path/to/paio/files/default_enforcement_rules_file;
```

***

```cpp
const std::string option_default_socket_name = "/tmp/9Lq7BNBnBycd6nxy.socket";
```

```cpp
const std::string option_default_address = "127.0.0.1";
```

```cpp
const int option_default_port = 12345;
```

```cpp
const bool option_execute_rule_on_receive = true;
```

```cpp
const HashingScheme option_default_hashing_algorithm_ = HashingScheme::MurmurHash_x86_32;
```

```cpp
const ChannelMode option_default_channel_mode = ChannelMode::fast_path;
```

```cpp
const bool option_default_channel_differentiation_workflow = true;
```

```cpp
const bool option_default_channel_differentiation_operation_type = false;
```

```cpp
const bool option_default_channel_differentiation_operation_context = false;
```

```cpp
const bool option_default_enforcement_object_differentiation_operation_type = true;
```

```cpp
const bool option_default_enforcement_object_differentiation_operation_context = true;
```

```cpp
const int option_default_channel_thread_pool_size = 4;
```

```cpp
const bool option_default_channel_statistic_collection = true;
```

```cpp
const bool option_default_object_statistic_collection = false;
```

```cpp
const StatisticMetric option_default_statistic_metric = StatisticMetric::counter;
```

```cpp
const ClassifierType option_default_statistic_classifier = ClassifierType::operation_context;
```

```cpp
const ContextType option_default_context_type = ContextType::LSM_KVS_DETAILED;
```
