```cpp
// constructors
PosixLayer ();
PosixLayer (std::shared_ptr<PaioStage> paio_stage_ptr);
PosixLayer (std::shared_ptr<PaioStage> paio_stage_ptr, const long& workflow_id);
PosixLayer (std::shared_ptr<PaioStage> paio_stage_ptr, const long& workflow_id, const int& operation_type, const int& operation_context);
~PosixLayer ();

// methods for creating Context objects
Context build_context_object ();
Context build_context_object (const long& workflow_id, const int& operation_type, const int& operation_context, const uint64_t& operation_size, const int& total_operations);

// define if the data plane has I/O transformation mechanisms
void set_io_transformation (bool value);

// POSIX calls
ssize_t write (int fd, const void* buf, size_t count);
ssize_t write (int fd, const void* buf, size_t count, const Context& context);
ssize_t read (int fd, void* buf, size_t count);
ssize_t read (int fd, void* buf, size_t count, const Context& context);
...
ssize_t posix_noop (const void* buf, size_t count);
ssize_t posix_noop (const void* buf, size_t count, const Context& context);
```