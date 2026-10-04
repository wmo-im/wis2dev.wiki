# Global Discovery Catalogue deployment

> For deployment steps on Amazon/AWS, please see https://github.com/wmo-im/wis2dev/wiki/DeploymentGDCAWS

## Overview

This page describes the deployment of wmo-resource-catalogue on the WIS2 global infrastructure testing environment, available at https://wmo-resource-catalogue.wis2dev.io.

### Infrastructure

wmo-resource-catalogue is deployed to the WIS2 Development environment with port 443 exposed both for the API and MQTT (via WebSockets).

### Software

wmo-resource-catalogue is powered by the [wmo-resource-catalogue](https://github.com/wmo-im/wmo-resource-catalogue) Reference Implementation.

## Deployment

wmo-resource-catalogue is deployed on an existing environment leverging an existing Traefik setup, and applies Traefik labels to Docker Compose as well as uses the Traefik bridge network.

### Initial setup

### Certificates

Certificates are automatically managed by Traefik.

### wmo-resource-catalogue

The WIS2 GDC is deployed as follows:

```bash
# change to gbnode user
sudo su - gbnode
git clone https://github.com/wmo-im/wmo-resource-catalogue.git
cd wmo-resource-catalogue
```

The default setup requires the following `wmo-resource-catalogue.env` file:

```env
export WMO_RESOURCE_CATALOGUE_LOGGING_LEVEL=DEBUG
export WMO_RESOURCE_CATALOGUE_API_URL=https://wmo-resource-catalogue.wis2dev.io
export WMO_RESOURCE_CATALOGUE_API_URL_DOCKER=http://wmo-resource-catalogue-api
export WMO_RESOURCE_CATALOGUE_BACKEND_TYPE=Elasticsearch
export WMO_RESOURCE_CATALOGUE_BACKEND_CONNECTION=http://wmo-resource-catalogue-backend:9200/wis2-discovery-metadata
export WMO_RESOURCE_CATALOGUE_BROKER_URL=mqtt://wmo-resource-catalogue:wmo-resource-catalogue@wmo-resource-catalogue-broker:1883
export WMO_RESOURCE_CATALOGUE_CACHE_URL=redis://wmo-resource-catalogue-cache:6379
#export WMO_RESOURCE_CATALOGUE_BROKER_URL=mqtts://everyone:everyone@gb.wis2dev.io:8883
export WMO_RESOURCE_CATALOGUE_CENTRE_ID=io-wis2dev-global-discovery-catalogue
export WMO_RESOURCE_CATALOGUE_COLLECTOR_URL=http://wmo-resource-catalogue-metrics-collector:8006
export WMO_RESOURCE_CATALOGUE_GB=mqtts://everyone:everyone@gb.wis2dev.io:8883
export WMO_RESOURCE_CATALOGUE_GB_TOPIC=cache/a/wis2/+/metadata
#export WMO_RESOURCE_CATALOGUE_GB_TOPIC=origin/a/wis2/+/metadata
export WMO_RESOURCE_CATALOGUE_PUBLISH_REPORTS=true
export WMO_RESOURCE_CATALOGUE_REJECT_ON_FAILING_ETS=false
export WMO_RESOURCE_CATALOGUE_RUN_KPI=false
export WMO_RESOURCE_CATALOGUE_EXPERIMENTAL=true

# enable/disable WIS2 / WIGOS catalogues
export WMO_RESOURCE_CATALOGUE_WIS2_GDC_ENABLED=true
export WMO_RESOURCE_CATALOGUE_WIGOS_GOFC_ENABLED=true

# global broker links
export WMO_RESOURCE_CATALOGUE_GB_LINK_METEOFRANCE="fr-meteo-france-global-broker,mqtts://everyone:everyone@globalbroker.meteo.fr:8883,Météo-France, Global Broker Service"
export WMO_RESOURCE_CATALOGUE_GB_LINK_CMA="cn-cma-global-broker,mqtts://everyone:everyone@gb.wis.cma.cn:8883,China Meteorological Agency, Global Broker Service"
export WMO_RESOURCE_CATALOGUE_GB_LINK_NOAA="us-noaa-nws-global-broker,mqtts://everyone:everyone@wis2globalbroker.nws.noaa.gov:8883,National Oceanic and Atmospheric Administration, National Weather Service, Global Broker Service"
export WMO_RESOURCE_CATALOGUE_GB_LINK_INMET="br-inmet-global-broker,mqtts://everyone:everyone@globalbroker.inmet.gov.br:8883,Instituto Nacional de Meteorologia (Brazil), Global Broker Service"
export WMO_RESOURCE_CATALOGUE_GB_LINK_WIS2DEV_IO="io-wis2dev-global-broker,mqtts://everyone:everyone@gb.wis2dev.io:8883,WIS2 Development network, Global Broker Service"

# GDC API HTML customizations
export WMO_RESOURCE_CATALOGUE_SERVER_ICON=https://www.canada.ca/etc/designs/canada/wet-boew/assets/favicon.ico
export WMO_RESOURCE_CATALOGUE_SERVER_LOGO=https://api.weather.gc.ca/static/img/img_eccc-logo.png

# GDC API service metadata
export WMO_RESOURCE_CATALOGUE_METADATA_IDENTIFICATION_TITLE=WMO Resource Catalogue (developkment)
export WMO_RESOURCE_CATALOGUE_METADATA_IDENTIFICATION_DESCRIPTION=${WMO_RESOURCE_CATALOGUE_METADATA_IDENTIFICATION_TITLE}
export WMO_RESOURCE_CATALOGUE_METADATA_IDENTIFICATION_TERMS_OF_SERVICE=https://eccc-msc.github.io/open-data/usage-policy/readme_en
export WMO_RESOURCE_CATALOGUE_METADATA_IDENTIFICATION_URL=https://eccc-msc.github.io/open-data/wmo-wis2/readme_en
export WMO_RESOURCE_CATALOGUE_METADATA_PROVIDER_URL=https://www.canada.ca/en/services/environment/weather.html
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_NAME=Tom Kralidis
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_POSITION=support
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_ADDRESS=77 Westmorland Street, Suite 260
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_CITY=Fredericton
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_STATEORPROVINCE=New Brunswick
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_POSTALCODE=E3B 6Z3
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_COUNTRY=Canada
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_PHONE=None
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_FAX=+01-416-802-5741
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_EMAIL=tomkralidis@gmail.com
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_URL=https://weather.gc.ca/mainmenu/contact_us_e.html
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_HOURS=Monday to Friday, 1300h - 2100h UTC
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_INSTRUCTIONS=During hours of service
export WMO_RESOURCE_CATALOGUE_METADATA_CONTACT_ROLE=host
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
-  wmo-resource-cataloguec-broker:
-    ports:
-      - 1883:1883  # default
-      - 1884:1884  # websockets
-  wmo-resource-catalogue-api:
-    ports:
-      - 8000:8080
-  wmo-resource-catalogue-grafana:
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
-      - wmo-resource-catalogue-net
+      - gbnet
     <<: *logging
 
   wmo-resource-catalogue-prometheus:
@@ -66,7 +66,7 @@ services:
     volumes:
       - ./wmo-resource-catalogue-monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
     networks:
-      - wmo-resource-catalogue-net
+      - gbnet
     <<: *logging
 
   wmo-resource-catalogue-grafana:
@@ -75,7 +75,7 @@ services:
     env_file:
       - wmo-resource-catalogue.env
     networks:
-      - wmo-resource-catalogue-net
+      - gbnet
     volumes:
       - ./wmo-resource-catalogue-monitoring/grafana/datasource.yml:/etc/grafana/provisioning/datasources/grafana-datasource.yml
     environment:
@@ -105,7 +105,7 @@ services:
       interval: 5s
       retries: 100
     networks:
-      - wmo-resource-catalogue-net
+      - gbnet
     <<: *logging
 
   wmo-resource-catalogue-broker:
@@ -116,8 +116,14 @@ services:
     env_file:
       - wmo-resource-catalogue.env
     networks:
-      - wmo-resource-catalogue-net
+      - gbnet
     <<: *logging
+    labels:
+      - traefik.enable=true
+      - traefik.http.routers.mqttws.rule=(Host(`wmo-resource-catalogue.wis2dev.io`) && PathPrefix(`/mqtt`))
+      - traefik.http.routers.mqttws.entrypoints=websecure
+      - traefik.http.routers.mqttws.tls=true
+      - traefik.http.services.mqttws.loadbalancer.server.port=1884
 
   wmo-resource-catalogue-metrics-collector:
     container_name: wmo-resource-catalogue-metrics-collector
@@ -127,7 +133,7 @@ services:
     env_file:
       - wmo-resource-catalogue.env
     networks:
-      - wmo-resource-catalogue-net
+      - gbnet
     depends_on:
       - wmo-resource-catalogue-broker
     <<: *logging
@@ -154,7 +160,7 @@ services:
     restart: always
     command: ["/venv/bin/pywis-pubsub", "subscribe", "--config", "/app/docker/pywis-pubsub.yml", "--verbosity", "DEBUG"]
     networks:
-      - wmo-resource-catalogue-net
+      - gbnet
     <<: *logging
 
   wmo-resource-catalogue-api:
@@ -174,12 +180,28 @@ services:
       - wmo-resource-catalogue.env
     restart: unless-stopped
     networks:
-      - wmo-resource-catalogue-net
+      - gbnet
     <<: *logging
+    labels:
+      traefik.enable: true
+
+      traefik.http.routers.wmo-resource-catalogue.entrypoints: websecure
+      traefik.http.routers.wmo-resource-catalogue.rule: Host("wmo-resource-catalogue.wis2dev.io")
+      traefik.http.routers.wmo-resource-catalogue.tls.certresolver: letsencrypt
+
+      traefik.http.services.wmo-resource-catalogue.loadbalancer.server.port: 8080
+      traefik.http.services.wmo-resource-catalogue.loadbalancer.server.scheme: http
+
+      traefik.http.routers.wmo-resource-catalogue.middlewares: wmo-resource-catalogue-headers
+
+      traefik.http.middlewares.wmo-resource-catalogue-headers.headers.browserXssFilter: true
+      traefik.http.middlewares.wmo-resource-catalogue-headers.headers.contentTypeNosniff: true
+      traefik.http.middlewares.wmo-resource-catalogue-headers.headers.frameDeny: true
 
 volumes:
   wmo-resource-catalogue-backend-data:
   wmo-resource-catalogue-management-data:
 
 networks:
-  wmo-resource-catalogue-net:
+  gbnet:
+    external: true
```

At this point wmo-resource-catalogue can be started as follows by running the `Makefile` startup target:

```bash
make up
```

wmo-resource-catalogue should then be available at https://wmo-resource-catalogue.wis2dev.io