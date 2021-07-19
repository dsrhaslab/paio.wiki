PAIO exposes to system designs a simple API that allows building enforcement objects.

```cpp
PStatus obj_configure (int conf, const std::vector<long>& configurations);
void obj_enforce (const Ticket& ticket, Result& result);
PStatus obj_collect_statistics (ObjectStatistics& statistics);
```

`obj_configure` provides the tuning knobs to update the enforcement object's internals. It enables the control plane to dynamically adjust the enforcement object to workload variations and new policies.

`obj_enforce` implements the I/O logic to apply over requests. It returns a `Result` object that contains the updated requests value after applying its logic. It also receives a `context object`that is used to employ different actions over the I/O request.

`obj_collect_statistics` collects I/O statistics specific to the implement enforcement object.