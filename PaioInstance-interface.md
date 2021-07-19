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
