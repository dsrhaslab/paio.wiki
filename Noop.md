The Noop enforcement object acts as a pass-through mechanism that submits requests to the next layer without additional data processing.
Currently, on `obj_enforce` the object copies the original I/O content to a `Result` object.
Both `obj_configure` and `obj_collect_statistics` do not implement anything.

```cpp
// constructors
NoopObject ();
NoopObject (const long& object_id);
NoopObject (const long& object_id, const std::string& tag_name);
~NoopObject ();

// EnforcementObject methods
PStatus obj_configure (int conf, const std::vector<long>& configurations);
void obj_enforce (const Ticket& ticket, Result& result);
PStatus obj_collect_statistics (ObjectStatistics& statistics);
```