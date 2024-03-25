# Test WIS2Node deployment

## Overview

This page describes the deployment of a test WIS2 Node useful to the WIS2 global infrastructure testing environment, available at https://testX.wis2dev.io. Each testX WIS2 Node will have its own URL

### Infrastructure

The testX can be deployed anywhere, with ports 443 and 8883 enabled.
At the moment (Mar'24) test1.wis2dev.io, is running on EWC at EUMETSAT.

### Software

The test WIS2 Node is powered by a series of docker containers: traefik, redis, mosquitto, caddy and [wis2dev-node](https://github.com/golfvert/FakeWIS2Node) that can be used to create random files and notification message conformant with WIS2 specifications.

## Deployment
