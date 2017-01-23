The reference configuration is [reference.conf](https://github.com/sorokinigor/akka-persistence-hazelcast/blob/master/src/main/resources/reference.conf).

## Hazelcast
Hazelcast should be configured via it's xml configuration.
By default, `hazelcast.xml` is used.

## Akka
To activate the plugin, you can use this snippet:
```
akka.persistence {
  journal.plugin = "hazelcast.journal"
  snapshot-store.plugin = "hazelcast.snapshot-store"
}
```