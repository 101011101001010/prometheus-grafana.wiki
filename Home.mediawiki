= Documentation =
Documentations for setting up Prometheus, Grafana, and the various exporters can be found at the sidebar.

= Exploration Summary =
== Prometheus Alert Manager ==
* Simple alerts such as checking thresholds, etc., should be manageable.
* Will need to further discuss what types of alerts we want before exploring further.

== Grafana ==
* Generally, visualisation tools are not as powerful as the individual, dedicated dashboards.
* Should still get the job done, but there will definitely be some tradeoffs.

== [Nagios] Node Exporter / SSH Exporter / Blackbox Exporter ==
* Most metrics obtained in Nagios should be obtainable in Prometheus using Node, SSH, Blackbox exporters.
* Metrics that are currently unobtainable '''''yet''''':
** Flapping
* Will need to verify results against actual Nagios dashboard.

== [Smokeping] Smokeping Prober ==
* Replicated "smokes" aren't as clear / obvious as Smokeping.
* Smoke graphs are harder to read.
* It still serves the purpose of burst pinging and showing variations.
* Overview dashboard (top 5 X, top 5 Y) is tedious to replicate.
* Will need to verify results against actual Smokeping dashboard.

== [PerfSONAR] Custom archive crawler ==
* Data crawling is slow - ~5-10 minutes to crawl everything.
* Replicating the dashboard on PerfSONAR is do-able, but not as detailed.

== [Graylog] Loki and Promtail ==
* Message overview is part of Grafana Explore.
** Not a dashboard.
** Need to manually enter query every time.
* Current Graylog dashboards can be replicated, but multi-variable graphs seem impossible at the moment.

== Docker Deployment ==
* Work in progress.