# Introduction
A plugin for [Akka Persistence](http://doc.akka.io/docs/akka/2.4/scala/persistence.html), which provides a journal
and a snapshot store backed by Hazelcast. Please, consider to read the documentation for the [plugin](https://github.com/sorokinigor/akka-persistence-hazelcast/wiki) 
and the [Hazelcast](https://hazelcast.org/documentation/) itself, before using it in your project.

# Prerequisites
The plugin is [tested](https://travis-ci.org/sorokinigor/akka-persistence-hazelcast) with:
* Scala 2.11/2.12
* Java 8
* Hazelcast 3.6+
* Akka  2.4.0+