# Elastic Stack: The Basics - [12-23-2026]

## What This Covers

An overview of the `Elastic Stack` components (`Elasticsearch`, `Logstash`, `Beats`, and `Kibana`), exploring logs in the `Kibana` `Discover` tab, and running basic `KQL` searches.

## Key Concepts

* The `Elastic Stack` combines four open-source tools: `Elasticsearch`, `Logstash`, `Beats`, and `Kibana` (the ELK tools plus `Beats`).
* `Elasticsearch` is a text-based search engine.
* `Logstash` collects and processes logs.
* `Beats` are agents installed on endpoints that collect data and send it to `Logstash`.
* `Kibana` provides the visual interface used to search, filter, build tables and pie charts, correlate activity, and create dashboards.
* `KQL` (Kibana Query Language) supports both free-text searches (such as `"United States"`, which returns events containing that text anywhere) and field-based searches (such as `source_ip: 192.163.231.224`, which matches only where the `source_ip` field has that value).
* In `Kibana`, the `Discover` tab lets you pick an index pattern to choose which `Elasticsearch` data to explore and set a time range (such as `Absolute`).
* The fields pane lets you add filters, visualize field data, and select fields to display logs as a table with columns.

## Commands/Tools Used

```text
# Free-text KQL search in Kibana Discover:
"United States"

# Field-based KQL search in Kibana Discover:
source_ip: 192.163.231.224
```

## What I Learned

I learned how the open-source tools in the `Elastic Stack` work together—`Beats` collects data from endpoints and sends it to `Logstash` to be processed, `Elasticsearch` handles text-based searching, and `Kibana` displays the results. I also learned how to use `Kibana`'s `Discover` tab by picking an index pattern, setting a date range like `Absolute`, using the fields pane to filter and build log tables or visualizations, and running free-text and field-based `KQL` queries.
