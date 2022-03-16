Which rules to load are defined in custom configuration of CommonFactory. Let's look at an example and break down every key-value pair.
```
{
  "cache_size": "50000",
  "event_batch_max_size": "10",
  "event_batch_send_interval": "1",
  "recon_name": "My_Recon",
  "configuration": "my_common_config_string",
  "rules": [
    {
      "configuration": "",
      "enabled": "true",
      "match_timeout": "300",
      "match_timeout_offset_ns": "0",
      "name": "simple_rule",
      "autoremove_timeout": "17:30"
    }
  ],
  "rules_package_path": "my_rules"
}
```
* `configuration` - this value is passed to `configure` method of rule upon its creation. Normally it is used to add some user-specific logic at the initialization time.
* `enabled` - if this rule should be used or not.
* `match_timeout` - matches with messages older than this value will be marked as "matched out of timeout" in events.
* `match_timeout_offset_ns` - added to previous parameter as nanoseconds.
* `name` - filename to search for in `rules_package_path`. Rule will be loaded from that file.
* `autoremove_timeout` - you may set a number here or a time in 24-hour format. In first case, messages older than that amount of seconds will be removed automatically. In second case, messages received before that time of day will be deleted.


Rules are Python classes which inherit base rule class of Recon. In order for rule to work, user must override some of its methods. Such methods are:
* `get_name` - this method must return a string. As implied in name, it is mostly used as a rule identifier in logging and events.
* `get_description` - must return a string. Name is self-explanatory.
* `get_attributes` - must return a list of lists of attributes. Every inner list is used as attributes to subscribe for in message router. 
* `description_of_groups` - must return a dictionary where keys are group ids and values are sets with group types. Group types will be explained later.
* `group` - within this method a message's `group_id` field must be set, otherwise the rest of the processing is skipped and message is essentially dropped. There's also `group_info` dictionary in ReconMessage. It is normally used to store information regarding choice of particular group, however, this dictionary is not changed within the Recon processing, so sometimes it may be used in more ingenious ways.
* `hash` - within this method a message's `hash` field must be set, otherwise the rest of the processing is skipped. It is a message identifier within one particular group - you may wish to use different hashes for same messages in different groups. Recon will match messages from the groups if they have the same hash. Identical to `group` method, there's a `hash_info` dictionary in ReconMessage.
* `check` - this method will be executed only if the last arrived message matched anything. Because of that, it has a list of messages as a parameter - matched messages will be there with the new one. It is expected from `check` to return an event which will be sent.


Group types:
* `single` - only one message with this one particular hash is allowed to be in this group type. If a new message arrives with the same hash, previous one is discarded.
* `multi` - any amount of messages with the same hash can be stored in this group. When matched, oldest will take priority.
* `shared` - that parameter means that group is shared among all rules and can be accessed from other rules, if they declared it in their `description_of_groups` method.
* `multi_match_all` - that parameter means that messages from this group are expected to match all the messages of the same hash even in multi groups. If message is directed to `multi_match_all` group, all messages with this hash from multi groups will be considered matched, not only the oldest one. As a consequence, `check` method may receive more messages than there are groups in this rule.


There are additional features of the rule which may prove useful:
* `common_configuration` property - it returns a value of key `configuration` on recon level from JSON file.
* `configure` method - it receives a value of key `configuration` on rule level from JSON file. It is called on rule initialization, in case you need specific logic on that step, you must override it.
* `put_shared_message` method - call it, and a COPY of message given is immediately processed through every rule in order to put this message to specified shared group. If some of the rules would be to put message to this group when it's already in there, it is not put again, however, the rest of the processing goes as usual.
* `queue_for_retransmitting` method - you may call it and specify a ReconMessage object. Upon reaching the end of processing, messages from this queue will be processed again. Please note that processing is considered complete only if `check` method was reached. Thus, this queue may not be processed immediately, but after closest match.
* `clear_cache` method - as the name implies, calling this method will wipe all data stored in message groups related to this rule.