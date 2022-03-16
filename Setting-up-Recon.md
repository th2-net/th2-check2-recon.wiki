To run Recon in your user script you must create Recon object and run its `start` method. Recon object requires:
* event router, which will be used to send events about Recon work;
* message router, from which messages will be read;
* its configuration.

Also GRPC router and MessageComparator can be passed.

In order to get those, you must use CommonFactory object. Please refer to `th2-common-py` wiki for further information. However, configuration is written by user and is stored in JSON file. Let's look at an example:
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
While explaining this config in detail, we will focus on Recon and skip the rules for now. Detailed explanation about rules can be found on next pages of this wiki. Please note that despite some of the values presentable as integers, every value of the key must be a string.
* `capacity` - maximum size of EVERY group within cache. This is not a cumulative value.
* `event_batch_max_size` - every event is packed in batches, which are sent when number of events within reaches this number. Thus, large numbers may lead to increased memory consumption.
* `event_batch_send_interval` - when this time since creation of batch expires, batch will be send without regard to its size.
* `recon_name` - a name to be shown in GUI.
* `configuration` - this parameter is reachable from every rule through a property. Its typical usage is some sort of common configuration for rules which don't have custom one.
* `rules` - a list of rules, which Recon applies to messages. Each rule in this list is a separate object.
* `rules_package_path` - a path to search for *.py files of the rules. Names are taken from rule's `name` key.