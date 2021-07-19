PAIO implements a token-bucket I/O mechanism whose goals is to **d**ynamically **r**ate **l**imit I/O requests (DRL).
The [token-bucket](https://en.wikipedia.org/wiki/Token_bucket) mechanism controls the rate and burstiness of I/O workflows.
The rate at which the bucket serves requests is given in tokens/s.
The bucket is configured with a `bucket size`, which delimits the maximum token capacity, and a `refill period` that defines the period to replenish the bucket. 
A `initialize` routine, used on `obj_configure`, creates a bucket with an initial size and refill period.
A `configure_rate` routine, used on `obj_configure`, changes the bucket's size according to a function between `r` (specified rate) and the refill period.
A `configure_refill_window` routine, used on `obj_configure`, changes the bucket's refill period.

On `obj_enforce` the bucket consumes `N` tokens. 
Upon each call, it verifies the context's size classifier and computes the number of tokens to be consumed, so the request can proceed. 
If not enough tokens are available, the request waits for the bucket to be refilled.
Currently, the cost of each request is assumed as constant *i.e.,* each byte of a `read` or `write` request represents a token.

Upon workload variations, the control plane may need to adjust the token rate.
To do so, it triggers a `obj_configure` call that adjusts the bucket size and/or refill period.

Besides the general statistic collection performed at channels, PAIO also allows to implement statistic collection at enforcement object level, and is given by `obj_collect_statistics` call.

```cpp
// constructors
DynamicRateLimiting ();
DynamicRateLimiting (const long& enforcement_object_id, const bool& collect_statistics);
~DynamicRateLimiting ();

// EnforcementObject methods
PStatus obj_configure (int conf, const std::vector<long>& configurations);
void obj_enforce (const Ticket& ticket, Result& result);
PStatus obj_collect_statistics (ObjectStatistics& statistics);

// DRL configure methods
PStatus initialize (const long& refill_period, const long& initial_rate);
void configure_rate (const long& rate);
void configure_refill_window (const long& refill_window); 
```

### DRL configurations
Similar to other enforcement objects, the DynamicRateLimiting object has a dedicated configuration file that specifies the default configurations of each DRL object created.

```cpp
// defines the existing types of token-buckets: normal uses the TokenBucket class, 
// which performs the refill operation arithmetically, while threaded uses the 
// TokenBucketThreaded class, that uses a background thread to refill the bucket
enum class TokenBucketType { normal = 1, threaded = 2 };
// defines the type of the token-bucket to use
const TokenBucketType drl_option_token_bucket_type = TokenBucketType::normal;
// default time unit of the DRL (and TokenBucket) object
const int drl_option_default_time_unit = Micros;
// enables/disable default collect object statistics
const bool drl_option_collect_statistics = false;
// defines the sliding window (in microseconds) of the token-bucket's statistics garbage collector
const uint64_t drl_option_gc_sliding_window = 5000000;
// defines the maximum size of token-bucket statistics to be held in memory 
const int drl_option_collect_statistics_max_size = 100;
```