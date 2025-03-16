# SaaS
Always Free
- New Relic
  - starts at $10
- [Better Stack](https://betterstack.com/pricing)
  - https://betterstack.com/community/comparisons/cloud-logging-tools/ 
- [sematext](https://sematext.com/pricing)
  - starts at $5
- [LogDNA](https://github.com/davidkhala/devops/wiki/Mezmo)


# Log aggregator
Alias: log forwarders, log shippers
## Loki
Loki is multi-tenant log aggregation system inspired by Prometheus.

## Fluentd
unified logging layer (log collector, processor, and aggregator )
- open source 
- created back in 2011 by the folks at [Treasure Data](https://www.treasuredata.com/). 
- Written in Ruby
- unify the differently formatted data into JSON objects and route it to different output destinations.
- de-facto standard log aggregator used for logging in Kubernetes

## Fluent Bit
is and is not alternative to Fluentd
- shared creator: created by the folks at [Treasure Data](https://www.treasuredata.com/) in 2015.


| Measures | Fluentd | Fluent Bit|
| ---- | ---- |---- |
| Memory | ~40MB | 450KB |
| Dependencies | Built as a Ruby Gem, which depends on some of gems | None, unless special plugin required |
| Plugins | > 650 | ~35 plugins |


![Use together with Fluentd](https://logz.io/wp-content/uploads/2018/06/flow-chart.png)
## Logstash 
L in ELK

## Beats 
lightweight alternative to LogStash