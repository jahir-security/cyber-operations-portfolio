# Splunk Basics - [12-21-2026]

## What This Covers

An introduction to `Splunk` as a SIEM platform, covering its main components, how to upload data into it, and running basic `SPL` searches.

## Key Concepts

* Core `Splunk` components and their roles: Forwarder, Indexer, and Search Head.
* Navigating the `Splunk` interface through the Splunk Bar and Apps Panel.
* Uploading a local JSON file into `Splunk` to search through it.
* Using `SPL` to search and filter log data.

## Commands/Tools Used

```text
# Starter SPL queries from TryHackMe to practice searching vpn_logs:

# Count all events in vpn_logs:
index=vpn_logs
| stats count

# Count events for a specific user:
index=vpn_logs
| spath
| search UserName="Maleena"
| stats count

# List usernames and event count for a source IP:
index=vpn_logs
| spath
| search Source_ip="107.14.182.38"
| stats values(UserName) as UserName count

# Count events where the source country is not France:
index=vpn_logs
| spath
| search Source_Country!="France"
| stats count

# Count events for a specific source IP:
index=vpn_logs
| spath
| search Source_ip="107.3.206.58"
| stats count
```

## What I Learned

I learned how `Splunk` brings together the Forwarder, Indexer, and Search Head, and how to navigate the UI using the Splunk Bar and Apps Panel. I also saw how to upload my own JSON file and run starter `SPL` queries with `spath`, `search`, and `stats` to filter logs by username, source IP, and country to find the data I need.
