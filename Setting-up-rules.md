In PAIO, a rule represents an action that updates the state of a data plane stage and are organized 
in three types: 
* <b>Housekeeping Rules.</b> Manage internal stage organization, including the creation, management, 
and deletion of <i>channels</i> and <i>enforcement objects</i>.
* <b>Differentiation Rules.</b> Classify and differentiate I/O requests at different levels of 
  granularity, namely <i>per-workflow</i>, <i>request type</i>, and <i>request context</i>.
* <b>Enforcement Rules.</b> Adjust the internal state of enforcement objects upon workload and 
system variations, or under manual configuration.
  
Rules can be defined in two ways.
Under regular settings (<i>i.e.,</i> executing with a control plane), all rules are submitted by the 
controller. Housekeeping and differentiation rules are submitted at startup time, after the connection 
handshake between the data plane stage and the SDS controller. Enforcement rules are submitted at 
execution time, adjusting the enforcement objects to meet the requirements of the targeted application. 
When running without control plane, the data plane stage is set with predefined rules, that are 
defined locally. These rules are used for bootstrapping the initial state of the data plane stage, 
being unaltered throughout execution time.

> **Note:** Currently, rules are set and parsed under a custom file format. As future work, rules will 
> be defined using a more suited format (<i>e.g.,</i> YAML).

***

### Creating HousekeepingRule files
Currently, PAIO enables users to create channels and enforcement objects through Housekeeping rules.
Each rule is made of a unique identifier (`rule-id`), the type of rule that is being submitted 
(`rule-type`), the channel identifier (`channel-id`), and several properties that vary depending on 
the type of rule being applied. 

`<rule-id> <rule-type> <channel-id> <properties>`

* `rule-id` is given by a numerical identifier (`uint64_t`);
* `rule-type` can be of type `create-channel` or `create-object`;
* `channel-id` is given by a numerical identifier (`long`);
* `properties` the remainder properties can be used to define the type of definition to be used in 
I/O classification, how requests should be differentiated (either at the channel or enforcement 
  object), as well as the type and initial configurations of enforcement objects. 


<b>create_channel</b>
  
`<rule-id> create_channel <channel-id> <context-type-definition> <workflow-id> <operation-type> <operation-context>`

Users can create a channel by directly specifying its rule.
To create a channel, besides the standard housekeeping rule's configurations, we also need to 
define the I/O differentiation of the channel.
Specifically, this allows to define which requests a channel can receive and enforce.
To do so, first we need to specify the request category to be considered, given by `context-type-definition`.
Categories define classifier type to be considered in I/O differentiation. 
Currently, PAIO supports the following classifier categories (but we can always add more):

* `paio_general` provides generic definitions for I/O requests to be classified. Currently, it 
  considers the main context of the operation (`foreground` or `background`) and its priority 
  (`high_priority` or `low_priority`).
* `posix` defines the operation type of POSIX applications, including both data, metadata, extended 
  attributes, and directory calls.
* `lsm_kvs_simple` defines a simplified version of the context of POSIX operations submitted from 
  LSM key-value stores, and includes flushes, high and low priority compactions, and foreground tasks.
* `lsm_kvs_detailed` defines a detailed version of the context of POSIX operations submitted from 
  LSM key-value stores, and includes flushes, compactions at different levels, and foreground tasks.
* `kvs` defines the operation type of operations submitted to key-value stores. 

After setting the classifier's type, it defines the `workflow-id` (numeric value that identifies an 
I/O workflow), the `operation-type` classifier, and the `operation-context` classifier. 

```
1 create_channel 1000 lsm_kvs_detailed 1000 no_op bg_flush
```

***

<b>create_object</b>    

`<rule-id> create_object <channel-id> <object-id> <context-type-definition> <operation-type> <operation-context> <object-type> <object-parameters>`

Users can create an enforcement object by directly specifying its rule.
To create an enforcement object and assign it to a channel, besides the standard housekeeping rule's 
configurations, we also need to define the object identifier (`object-id`), the I/O differentiation 
of the object, as well as its type (`object-type`) and initial setting (`object-parameters`).

The `context-type-definition`, the `operation-type`, and `operation-context` classifiers are similar 
to those described in the **create_channel** section.

Currently, PAIO supports two type of objects: `Noop` (specified as `noop`) and `DRL` (specified as 
`drl`). 
* `noop` implements a pass-through mechanism i.e., requests are submitted to the next layer without 
  additional data processing. Noop does not require additional properties.
* `drl` implements a token-bucket, whose goal is to dynamically rate limit I/O requests. The rate at 
  which the bucket serves requests is given in *tokens/s*. The initial configuration of DRL is given 
  by a `refill_period` that defines the period in microseconds to replenish the bucket and an 
  initial `rate`. 

```
5 create_object 1000 1 lsm_kvs_detailed bg_flush bg_flush drl 10000 10000
```

***

### Creating DifferentiationRule files

> **Note:** The differentiation rules are embedded with the housekeeping ones.The separation 
> between housekeeping and differentiation rules will be considered for future work.

***

### Creating EnforcementRule files

Currently, PAIO enables users to change the original state of enforcement objects, at runtime, through Enforcement rules. 
Each rule is made of a unique identifier (`rule-id`), the channel identifier (`channel-id`), the enforcement object identifier (`object-id`), the type of the enforcement object (`object-type`), the type of the operation being applied over the enforcement object (`operation-type`), and additional configurations (`rule-configurations`).
Enforcement rules are submitted to enforcement objects through the `obj_configure` call.

```
<rule-id> <channel-id> <object-id> <object-type> <operation-type> <operation-configurations>
```

* `rule-id` is given by a numerical identifier (`uint64_t`);
* `channel-id` is given by a numerical identifier (`long`);
* `object-id` is given by a numerical identifier (`long`);
* `object-type` is defined in textual format (`std::string`), containing the type of enforcement object such as `noop` or `drl`;
* `operation-type` is defined in textual format (`std::string`), and represents the operation being applied over the enforcement object. Each enforcement object contains each own set of operations. For example, `drl` provides the `init`, `rate`, and `refill` operations;
* `operation-configurations` is defined in numerical format (`long`), and depending on the operation type, can comprise none, one, or several configuration values.