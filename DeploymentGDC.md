# Global Discovery Catalogue deployment

> For deployment steps on Amazon/AWS, please see https://github.com/wmo-im/wis2dev/wiki/DeploymentGDCAWS

## Overview

This page describes the deployment of wis2-gdc on the WIS2 global infrastructure testing environment, available at https://gdc.wis2dev.io.

### Infrastructure

wis2-gdc is deployed to the WIS2 Development environment with port 443 exposed both for the API and MQTT (via WebSockets).

### Software

wis2-gdc is powered by the [wis2-gdc](https://github.com/wmo-im/wis2-gdc) Reference Implementation.

## Deployment

wis2-gdc is deployed on an existing environment leverging an existing Traefik setup, and applies Traefik labels to Docker Compose as well as uses the Traefik bridge network.

### Initial setup

### Certificates

Certificates are automatically managed by Traefik.

### wis2-gdc

The WIS2 GDC is deployed as follows:

```bash
# change to gbnode user
sudo su - gbnode
git clone https://github.com/wmo-im/wis2-gdc.git
cd wis2-gdc
```

The default setup requires the following `wis2-gdc.env` file:

```env
export WIS2_GDC_LOGGING_LEVEL=DEBUG
export WIS2_GDC_API_URL=https://gdc.wis2dev.io
export WIS2_GDC_API_URL_DOCKER=http://wis2-gdc-api
export WIS2_GDC_BACKEND_TYPE=Elasticsearch
export WIS2_GDC_BACKEND_CONNECTION=http://wis2-gdc-backend:9200/wis2-discovery-metadata
export WIS2_GDC_BROKER_URL=mqtt://wis2-gdc:wis2-gdc@wis2-gdc-broker:1883
export WIS2_GDC_CACHE_URL=redis://wis2-gdc-cache:6379
#export WIS2_GDC_BROKER_URL=mqtts://everyone:everyone@gb.wis2dev.io:8883
export WIS2_GDC_CENTRE_ID=io-wis2dev-global-discovery-catalogue
export WIS2_GDC_COLLECTOR_URL=http://wis2-gdc-metrics-collector:8006
export WIS2_GDC_GB=mqtts://everyone:everyone@gb.wis2dev.io:8883
export WIS2_GDC_GB_TOPIC=cache/a/wis2/+/metadata
#export WIS2_GDC_GB_TOPIC=origin/a/wis2/+/metadata
export WIS2_GDC_PUBLISH_REPORTS=true
export WIS2_GDC_REJECT_ON_FAILING_ETS=false
export WIS2_GDC_RUN_KPI=false
export WIS2_GDC_EXPERIMENTAL=true

# global broker links
export WIS2_GDC_GB_LINK_METEOFRANCE="fr-meteo-france-global-broker,mqtts://everyone:everyone@globalbroker.meteo.fr:8883,Météo-France, Global Broker Service"
export WIS2_GDC_GB_LINK_CMA="cn-cma-global-broker,mqtts://everyone:everyone@gb.wis.cma.cn:8883,China Meteorological Agency, Global Broker Service"
export WIS2_GDC_GB_LINK_NOAA="us-noaa-nws-global-broker,mqtts://everyone:everyone@wis2globalbroker.nws.noaa.gov:8883,National Oceanic and Atmospheric Administration, National Weather Service, Global Broker Service"
export WIS2_GDC_GB_LINK_INMET="br-inmet-global-broker,mqtts://everyone:everyone@globalbroker.inmet.gov.br:8883,Instituto Nacional de Meteorologia (Brazil), Global Broker Service"
export WIS2_GDC_GB_LINK_WIS2DEV_IO="io-wis2dev-global-broker,mqtts://everyone:everyone@gb.wis2dev.io:8883,WIS2 Development network, Global Broker Service"

# GDC API HTML customizations
export WIS2_GDC_SERVER_ICON=https://www.canada.ca/etc/designs/canada/wet-boew/assets/favicon.ico
export WIS2_GDC_SERVER_LOGO=https://api.weather.gc.ca/static/img/img_eccc-logo.png

# GDC API service metadata
export WIS2_GDC_METADATA_IDENTIFICATION_TITLE=WMO WIS2 Development Network GDC
export WIS2_GDC_METADATA_IDENTIFICATION_DESCRIPTION=${WIS2_GDC_METADATA_IDENTIFICATION_TITLE}
export WIS2_GDC_METADATA_IDENTIFICATION_TERMS_OF_SERVICE=https://eccc-msc.github.io/open-data/usage-policy/readme_en
export WIS2_GDC_METADATA_IDENTIFICATION_URL=https://eccc-msc.github.io/open-data/wmo-wis2/readme_en
export WIS2_GDC_METADATA_PROVIDER_URL=https://www.canada.ca/en/services/environment/weather.html
export WIS2_GDC_METADATA_CONTACT_NAME=Tom Kralidis
export WIS2_GDC_METADATA_CONTACT_POSITION=support
export WIS2_GDC_METADATA_CONTACT_ADDRESS=77 Westmorland Street, Suite 260
export WIS2_GDC_METADATA_CONTACT_CITY=Fredericton
export WIS2_GDC_METADATA_CONTACT_STATEORPROVINCE=New Brunswick
export WIS2_GDC_METADATA_CONTACT_POSTALCODE=E3B 6Z3
export WIS2_GDC_METADATA_CONTACT_COUNTRY=Canada
export WIS2_GDC_METADATA_CONTACT_PHONE=None
export WIS2_GDC_METADATA_CONTACT_FAX=+01-416-802-5741
export WIS2_GDC_METADATA_CONTACT_EMAIL=tomkralidis@gmail.com
export WIS2_GDC_METADATA_CONTACT_URL=https://weather.gc.ca/mainmenu/contact_us_e.html
export WIS2_GDC_METADATA_CONTACT_HOURS=Monday to Friday, 1300h - 2100h UTC
export WIS2_GDC_METADATA_CONTACT_INSTRUCTIONS=During hours of service
export WIS2_GDC_METADATA_CONTACT_ROLE=host
```

..as well as the following changes to the default Docker Compose setup:

```diff
diff --git a/docker-compose.override.yml b/docker-compose.override.yml
index a816fea..ec29be2 100644
--- a/docker-compose.override.yml
+++ b/docker-compose.override.yml
@@ -18,15 +18,3 @@
 # under the License.
 #
 ###############################################################################
-
-services:
-  wis2-gdc-broker:
-    ports:
-      - 1883:1883  # default
-      - 1884:1884  # websockets
-  wis2-gdc-api:
-    ports:
-      - 8000:8080
-  wis2-gdc-grafana:
-    ports:
-      - 3000:3000
diff --git a/docker-compose.yml b/docker-compose.yml
index 89a3627..2e8b7fd 100644
--- a/docker-compose.yml
+++ b/docker-compose.yml
@@ -57,7 +57,7 @@ services:
       interval: 5s
       retries: 100
     networks:
-      - wis2-gdc-net
+      - gbnet
     <<: *logging
 
   wis2-gdc-prometheus:
@@ -66,7 +66,7 @@ services:
     volumes:
       - ./wis2-gdc-monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
     networks:
-      - wis2-gdc-net
+      - gbnet
     <<: *logging
 
   wis2-gdc-grafana:
@@ -75,7 +75,7 @@ services:
     env_file:
       - wis2-gdc.env
     networks:
-      - wis2-gdc-net
+      - gbnet
     volumes:
       - ./wis2-gdc-monitoring/grafana/datasource.yml:/etc/grafana/provisioning/datasources/grafana-datasource.yml
     environment:
@@ -105,7 +105,7 @@ services:
       interval: 5s
       retries: 100
     networks:
-      - wis2-gdc-net
+      - gbnet
     <<: *logging
 
   wis2-gdc-broker:
@@ -116,8 +116,14 @@ services:
     env_file:
       - wis2-gdc.env
     networks:
-      - wis2-gdc-net
+      - gbnet
     <<: *logging
+    labels:
+      - traefik.enable=true
+      - traefik.http.routers.mqttws.rule=(Host(`gdc.wis2dev.io`) && PathPrefix(`/mqtt`))
+      - traefik.http.routers.mqttws.entrypoints=websecure
+      - traefik.http.routers.mqttws.tls=true
+      - traefik.http.services.mqttws.loadbalancer.server.port=1884
 
   wis2-gdc-metrics-collector:
     container_name: wis2-gdc-metrics-collector
@@ -127,7 +133,7 @@ services:
     env_file:
       - wis2-gdc.env
     networks:
-      - wis2-gdc-net
+      - gbnet
     depends_on:
       - wis2-gdc-broker
     <<: *logging
@@ -154,7 +160,7 @@ services:
     restart: always
     command: ["/venv/bin/pywis-pubsub", "subscribe", "--config", "/app/docker/pywis-pubsub.yml", "--verbosity", "DEBUG"]
     networks:
-      - wis2-gdc-net
+      - gbnet
     <<: *logging
 
   wis2-gdc-api:
@@ -174,12 +180,28 @@ services:
       - wis2-gdc.env
     restart: unless-stopped
     networks:
-      - wis2-gdc-net
+      - gbnet
     <<: *logging
+    labels:
+      traefik.enable: true
+
+      traefik.http.routers.wis2-gdc.entrypoints: websecure
+      traefik.http.routers.wis2-gdc.rule: Host("gdc.wis2dev.io")
+      traefik.http.routers.wis2-gdc.tls.certresolver: letsencrypt
+
+      traefik.http.services.wis2-gdc.loadbalancer.server.port: 8080
+      traefik.http.services.wis2-gdc.loadbalancer.server.scheme: http
+
+      traefik.http.routers.wis2-gdc.middlewares: wis2-gdc-headers
+
+      traefik.http.middlewares.wis2-gdc-headers.headers.browserXssFilter: true
+      traefik.http.middlewares.wis2-gdc-headers.headers.contentTypeNosniff: true
+      traefik.http.middlewares.wis2-gdc-headers.headers.frameDeny: true
 
 volumes:
   wis2-gdc-backend-data:
   wis2-gdc-management-data:
 
 networks:
-  wis2-gdc-net:
+  gbnet:
+    external: true
```

At this point wis2-gdc can be started as follows by running the `Makefile` startup target:

```bash
make up
```

wis2-gdc should then be available at https://gdc.wis2dev.io