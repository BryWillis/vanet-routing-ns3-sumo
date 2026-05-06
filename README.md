# VANET Routing Protocol Evaluation using NS-3 and SUMO

## Project Overview

This project evaluates the performance of three VANET routing protocols using SUMO-generated mobility traces integrated with NS-3.41.

The routing protocols compared are:

- AODV: baseline reactive routing protocol
- OLSR: proactive routing variant
- DSR: source-routing variant

The project evaluates routing behavior across three controlled synthetic topologies:

- Urban grid
- Highway
- Mixed-urban

## Research Question

How do vehicle speed and traffic density affect Packet Delivery Ratio, End-to-End Delay, and Routing Overhead for the routing protocols AODV, DSR, and OLSR in a simulated VANET environment, and which protocol best balance's reliability and control cost across urban, highway, and mixed-urban scenarios?

## Metrics

The measured metrics are:

- Packet Delivery Ratio, PDR (%)
- End-to-End Delay (ms)
- Routing Overhead (packets)

Note: DSR delay is reported as N/A because the current NS-3.41 measurement method did not reliably capture DSR delay. DSR is still evaluated using PDR and routing overhead.

## Experimental Design

Main experiment:

```text
3 topologies × 3 speeds × 3 densities × 3 protocols = 81 simulation runs
