## Monitoring 
Monitoring is a crucial feature for any successful company in a disputed market. It allows companies to understand application and user behavior quickly, identify bugs, and scale an application due to usage as needed. Due to the increasing number of services running in a distributed manner, observability tools have become important for dev (and DevOps) teams as systems became too hard to be monitored manually.

## Prometheus/Grafana
[Prometheus] and [Grafana] can be used as complementary services that, together, provide a robust time-series database Monitoring is a crucial feature for any successful company in a disputed market. It allows companies to understand application and user behavior quickly, identify bugs, and scale an application due to usage as needed.
 
## Prometheus in a nutshell

Prometheus periodically pulls (or "scrapes") metrics in a [text-based format] from targets over HTTP and stores the collected data in a local time series database. A target can either be an application that directly tracks and exposes Prometheus metrics about itself, or it could be an intermediary piece of software (a so-called "exporter") that translates metrics from an existing system (like a MySQL server) into the Prometheus metrics exposition format. The Prometheus server then makes the collected data available for queries, either via its built-in web UI, using dashboarding tools such as [Grafana], or by direct use of its [HTTP API]. 
 
## Prometheus architecture
![image](https://user-images.githubusercontent.com/47626619/183673993-fea08a7b-16e6-48af-af78-a77d966fe4c4.png)

The Prometheus server is where the data is stored, with many nodes to scale the influx of data “received.” Applications don’t send data to Prometheus; it is Prometheus that pulls data from the monitored systems. Of course, not all apps are well suited for a pull scheme, so it is possible to create a push gateway to serve as an intermediate service. The push service can also be used for a short-lived process like a serverless application, which is created and destroyed too fast to be discovered by the server without having its data pushed.   

[Prometheus Server](https://github.com/prometheus/prometheus)[⚑](https://lyz-code.github.io/blue-book/devops/prometheus/prometheus_architecture/#prometheus-server) 
The server is the brain of any web or mobile application. Prometheus server does the same for Prometheus services or clusters. It collects multi-dimensional data in time series and then analyzes and aggregates the collected data. The process of collecting metrics is called scraping. 
Prometheus servers have the following assignments: 
•	Periodically scrape and store metrics from instrumented jobs, either directly or via an intermediary push gateway for short-lived jobs. 
•	Run rules over scraped data to either record new timeseries from existing data or generate alerts. 
•	Discovers new targets from the Service discovery. 
•	Push alerts to the Alertmanager. 
•	Executes PromQL queries 
 
Alertmanager
Alertmanager will send notifications to your configured notification channels when your Kubernetes cluster meets pre-configured events and metrics rules in the Prometheus server. These rules can include sending critical messages when an unhealthy node is detected, or sending a warning message when node [resource consumption is reaching its limit](https://www.containiq.com/post/setting-and-rightsizing-kubernetes-resource-limits). You can configure the Alertmanager to send event notifications to a number of channels, including email, Slack, webhook, and other common platforms. Furthermore, Alertmanager offers the ability to group related alerts into a single notification, and to suppress alerts triggered by problems for which notifications have already been sent.
Resource Approaching Capacity Limit 
Processing Jobs Not Running
Nodes in a NotReady State
targets
Prometheus targets represent how Prometheus extracts metrics from a different resource. In many cases, the metrics are exposed by the services themselves, such as Kubernetes. In this case, Prometheus collects metrics directly. But in some instances, like in unexposed services, Prometheus has to use exporters

Exporters
 in most cases, metrics are self-exposed by the service. In such cases, Prometheus automatically collects metrics. In other cases, Prometheus needs to scrape metrics. Exporters are third-party tools that help scrape metrics when it is not feasible to extract metrics directly. Some exporters are official, while others are not officially declared in the Prometheus Github organization.
Prometheus exporters can go into various categories such as database exporters, hardware related, issue trackers, storage, HTTP, APIs, logging,Monitoring is a crucial feature for any successful company in a disputed market. It allows companies to understand application and user behavior quickly, identify bugs, and scale an application due to usage as needed. Due to the increasing number of services running in a distributed manner, observability tools have become important for dev (and DevOps) teams as systems became too hard to be monitored manually. 
[Prometheus](https://prometheus.io/) and [Grafana](https://grafana.com/) can be used as complementary services that, together, provide a robust time-series database with excellent data visualization 
 
 
Prometheus then periodically pulls (or "scrapes") metrics in a [text-based format](https://prometheus.io/docs/instrumenting/exposition_formats/) from these targets over HTTP and stores the collected data in a local time series database. A target can either be an application that directly tracks and exposes Prometheus metrics about itself, or it could be an intermediary piece of software (a so-called "exporter") that translates metrics from an existing system (like a MySQL server) into the Prometheus metrics exposition format. The Prometheus server then makes the collected data available for queries, either via its built-in web UI, using dashboarding tools such as [Grafana](https://grafana.com/), or by direct use of its [HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/). 
 
The Prometheus server is where the data is stored, with many nodes to scale the influx of data “received.” Applications don’t send data to Prometheus; it is Prometheus that pulls data from the monitored systems. Of course, not all apps are well suited for a pull scheme, so it is possible to create a push gateway to serve as an intermediate service. The push service can also be used for a short-lived process like a serverless application, which is created and destroyed too fast to be discovered by the server without having its data pushed.   

[Prometheus Server](https://github.com/prometheus/prometheus)[⚑](https://lyz-code.github.io/blue-book/devops/prometheus/prometheus_architecture/#prometheus-server) 
The server is the brain of any web or mobile application. Prometheus server does the same for Prometheus services or clusters. It collects multi-dimensional data in time series and then analyzes and aggregates the collected data. The process of collecting metrics is called scraping. 
Prometheus servers have the following assignments: 
•	Periodically scrape and store metrics from instrumented jobs, either directly or via an intermediary push gateway for short-lived jobs. 
•	Run rules over scraped data to either record new timeseries from existing data or generate alerts. 
•	Discovers new targets from the Service discovery. 
•	Push alerts to the Alertmanager. 
•	Executes PromQL queries 
 
Alertmanager
Alertmanager will send notifications to your configured notification channels when your Kubernetes cluster meets pre-configured events and metrics rules in the Prometheus server. These rules can include sending critical messages when an unhealthy node is detected, or sending a warning message when node [resource consumption is reaching its limit](https://www.containiq.com/post/setting-and-rightsizing-kubernetes-resource-limits). You can configure the Alertmanager to send event notifications to a number of channels, including email, Slack, webhook, and other common platforms. Furthermore, Alertmanager offers the ability to group related alerts into a single notification, and to suppress alerts triggered by problems for which notifications have already been sent.
Resource Approaching Capacity Limit 
Processing Jobs Not Running
Nodes in a NotReady State
targets
Prometheus targets represent how Prometheus extracts metrics from a different resource. In many cases, the metrics are exposed by the services themselves, such as Kubernetes. In this case, Prometheus collects metrics directly. But in some instances, like in unexposed services, Prometheus has to use exporters

Exporters
 in most cases, metrics are self-exposed by the service. In such cases, Prometheus automatically collects metrics. In other cases, Prometheus needs to scrape metrics. Exporters are third-party tools that help scrape metrics when it is not feasible to extract metrics directly. Some exporters are official, while others are not officially declared in the Prometheus Github organization.
Prometheus exporters can go into various categories such as database exporters, hardware related, issue trackers, storage, HTTP, APIs, logging,Monitoring is a crucial feature for any successful company in a disputed market. It allows companies to understand application and user behavior quickly, identify bugs, and scale an application due to usage as needed. Due to the increasing number of services running in a distributed manner, observability tools have become important for dev (and DevOps) teams as systems became too hard to be monitored manually. 
[Prometheus](https://prometheus.io/) and [Grafana](https://grafana.com/) can be used as complementary services that, together, provide a robust time-series database with excellent data visualization 
 
 
Prometheus then periodically pulls (or "scrapes") metrics in a [text-based format](https://prometheus.io/docs/instrumenting/exposition_formats/) from these targets over HTTP and stores the collected data in a local time series database. A target can either be an application that directly tracks and exposes Prometheus metrics about itself, or it could be an intermediary piece of software (a so-called "exporter") that translates metrics from an existing system (like a MySQL server) into the Prometheus metrics exposition format. The Prometheus server then makes the collected data available for queries, either via its built-in web UI, using dashboarding tools such as [Grafana](https://grafana.com/), or by direct use of its [HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/). 
 
The Prometheus server is where the data is stored, with many nodes to scale the influx of data “received.” Applications don’t send data to Prometheus; it is Prometheus that pulls data from the monitored systems. Of course, not all apps are well suited for a pull scheme, so it is possible to create a push gateway to serve as an intermediate service. The push service can also be used for a short-lived process like a serverless application, which is created and destroyed too fast to be discovered by the server without having its data pushed.   

[Prometheus Server](https://github.com/prometheus/prometheus)[⚑](https://lyz-code.github.io/blue-book/devops/prometheus/prometheus_architecture/#prometheus-server) 
The server is the brain of any web or mobile application. Prometheus server does the same for Prometheus services or clusters. It collects multi-dimensional data in time series and then analyzes and aggregates the collected data. The process of collecting metrics is called scraping. 
Prometheus servers have the following assignments: 
•	Periodically scrape and store metrics from instrumented jobs, either directly or via an intermediary push gateway for short-lived jobs. 
•	Run rules over scraped data to either record new timeseries from existing data or generate alerts. 
•	Discovers new targets from the Service discovery. 
•	Push alerts to the Alertmanager. 
•	Executes PromQL queries 
 
Alertmanager
Alertmanager will send notifications to your configured notification channels when your Kubernetes cluster meets pre-configured events and metrics rules in the Prometheus server. These rules can include sending critical messages when an unhealthy node is detected, or sending a warning message when node [resource consumption is reaching its limit](https://www.containiq.com/post/setting-and-rightsizing-kubernetes-resource-limits). You can configure the Alertmanager to send event notifications to a number of channels, including email, Slack, webhook, and other common platforms. Furthermore, Alertmanager offers the ability to group related alerts into a single notification, and to suppress alerts triggered by problems for which notifications have already been sent.
Resource Approaching Capacity Limit 
Processing Jobs Not Running
Nodes in a NotReady State
targets
Prometheus targets represent how Prometheus extracts metrics from a different resource. In many cases, the metrics are exposed by the services themselves, such as Kubernetes. In this case, Prometheus collects metrics directly. But in some instances, like in unexposed services, Prometheus has to use exporters

Exporters
 in most cases, metrics are self-exposed by the service. In such cases, Prometheus automatically collects metrics. In other cases, Prometheus needs to scrape metrics. Exporters are third-party tools that help scrape metrics when it is not feasible to extract metrics directly. Some exporters are official, while others are not officially declared in the Prometheus Github organization.
Prometheus exporters can go into various categories such as database exporters, hardware related, issue trackers, storage, HTTP, APIs, logging,with excellent data visualization 
 
 
Prometheus then periodically pulls (or "scrapes") metrics in a [text-based format](https://prometheus.io/docs/instrumenting/exposition_formats/) from these targets over HTTP and stores the collected data in a local time series database. A target can either be an application that directly tracks and exposes Prometheus metrics about itself, or it could be an intermediary piece of software (a so-called "exporter") that translates metrics from an existing system (like a MySQL server) into the Prometheus metrics exposition format. The Prometheus server then makes the collected data available for queries, either via its built-in web UI, using dashboarding tools such as [Grafana](https://grafana.com/), or by direct use of its [HTTP API](https://prometheus.io/docs/prometheus/latest/querying/api/). 
 
The Prometheus server is where the data is stored, with many nodes to scale the influx of data “received.” Applications don’t send data to Prometheus; it is Prometheus that pulls data from the monitored systems. Of course, not all apps are well suited for a pull scheme, so it is possible to create a push gateway to serve as an intermediate service. The push service can also be used for a short-lived process like a serverless application, which is created and destroyed too fast to be discovered by the server without having its data pushed.   

[Prometheus Server](https://github.com/prometheus/prometheus)[⚑](https://lyz-code.github.io/blue-book/devops/prometheus/prometheus_architecture/#prometheus-server) 
The server is the brain of any web or mobile application. Prometheus server does the same for Prometheus services or clusters. It collects multi-dimensional data in time series and then analyzes and aggregates the collected data. The process of collecting metrics is called scraping. 
Prometheus servers have the following assignments: 
•	Periodically scrape and store metrics from instrumented jobs, either directly or via an intermediary push gateway for short-lived jobs. 
•	Run rules over scraped data to either record new timeseries from existing data or generate alerts. 
•	Discovers new targets from the Service discovery. 
•	Push alerts to the Alertmanager. 
•	Executes PromQL queries 
 
Alertmanager
Alertmanager will send notifications to your configured notification channels when your Kubernetes cluster meets pre-configured events and metrics rules in the Prometheus server. These rules can include sending critical messages when an unhealthy node is detected, or sending a warning message when node [resource consumption is reaching its limit](https://www.containiq.com/post/setting-and-rightsizing-kubernetes-resource-limits). You can configure the Alertmanager to send event notifications to a number of channels, including email, Slack, webhook, and other common platforms. Furthermore, Alertmanager offers the ability to group related alerts into a single notification, and to suppress alerts triggered by problems for which notifications have already been sent.
Resource Approaching Capacity Limit 
Processing Jobs Not Running
Nodes in a NotReady State
targets
Prometheus targets represent how Prometheus extracts metrics from a different resource. In many cases, the metrics are exposed by the services themselves, such as Kubernetes. In this case, Prometheus collects metrics directly. But in some instances, like in unexposed services, Prometheus has to use exporters

Exporters
 in most cases, metrics are self-exposed by the service. In such cases, Prometheus automatically collects metrics. In other cases, Prometheus needs to scrape metrics. Exporters are third-party tools that help scrape metrics when it is not feasible to extract metrics directly. Some exporters are official, while others are not officially declared in the Prometheus Github organization.
Prometheus exporters can go into various categories such as database exporters, hardware related, issue trackers, storage, HTTP, APIs, logging,