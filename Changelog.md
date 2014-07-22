### Changes between 0.3.2 and 0.3.3

- [#15](https://github.com/krasserm/akka-persistence-cassandra/issues/15). Configured write consistency levels are not ignored any more. Thanks to [pwilby](https://github.com/pwilby). 
- [#14](https://github.com/krasserm/akka-persistence-cassandra/pull/14). Make Cassandra ports configurable. Thanks to [snovgorodtsev](https://github.com/snovgorodtsev).

### Changes between 0.3.1 and 0.3.2

- [#12](https://github.com/krasserm/akka-persistence-cassandra/pull/12). Datacenter awareness. Thanks to [Gary Malouf](https://github.com/gmalouf).
- [#11](https://github.com/krasserm/akka-persistence-cassandra/pull/11). Authentication support. Thanks to [Hannes Stockner](https://github.com/hannesstockner).
- Upgrade to Akka 2.3.4
- Upgrade to akka-persistence-testkit 0.3.3

### Changes between 0.3 and 0.3.1

- [#9](https://github.com/krasserm/akka-persistence-cassandra/issues/8) Persistent channel fails to recover when delivery of all messages have been confirmed. Related, processors from which all messages have been deleted fails to recover too.
