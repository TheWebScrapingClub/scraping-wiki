---
name: snowflake
type: entity
category: tool
first_seen: 2026-12-02
last_updated: '2026-12-05'
sources:
- log-snowflake-on-a-pi-3.md
- snowflake-torproject-org.md
---

# Snowflake

## What it is

Snowflake is a proxy that allows users in censored regions to access Tor through another user's internet connection. It enables individuals to bypass internet restrictions and connect to the Tor network by leveraging the bandwidth of volunteers.

## How it works

A Snowflake proxy acts as an intermediary, relaying traffic between users in censored regions and the Tor network. Volunteers run Snowflake clients on their own internet connections, providing the necessary bandwidth for others to access Tor. This distributed approach helps to circumvent censorship by making it difficult to block access to the Tor network.

The system is designed to be lightweight and cost-effective, with minimal impact on the volunteer's internet connection and system resources. The source document details the setup on a Raspberry Pi, highlighting its low resource consumption in terms of CPU, memory, and bandwidth.

## TWSC experience

Not yet tested by TWSC.

## Known limitations

The source document mentions that the Raspberry Pi experienced restarts when memory usage climbed above 95%, suggesting a potential limitation related to memory management or system stability under high load. It also notes that the version of Snowflake included with the Linux distribution might affect its functionality for users in Russia.

## Related

- [3rd-party-proxy](../entities/3rd-party-proxy.md)
- [torgrid](../entities/torgrid.md)
- [transparenttorproxy](../entities/transparenttorproxy.md)


## Sources

- [https://www.handsomeboyscomputer.club/log/snowflake-on-a-pi-3/](https://www.handsomeboyscomputer.club/log/snowflake-on-a-pi-3/)
