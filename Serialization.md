The plugin uses [Akka Serialization](http://doc.akka.io/docs/akka/2.4/scala/serialization.html) to serialize/deserialize journals' events and snapshots to/from Hazelcast. 
Consequently, any event or snapshot must be available for it.

Hazelcast's serialization facilities are not used for user data. Even though, internally, keys for events/snapshots are instances of [DataSerializable](http://docs.hazelcast.org/docs/3.7/manual/html-single/index.html#implementing-dataserializable), still, you do not need to configure Hazelcast serialization in order to use this plugin.
