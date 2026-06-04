# Global Discovery Catalogue deployment

## Overview

This page describes the deployment of the WIS2 GDC on the WIS2 global infrastructure testing environment, available at https://gdc.wis2dev.io.

### Infrastructure

The WIS2 GDC is deployed to the WIS2 Development environment with ports 443 and 8883 enabled.

### Software

The WIS2 GDC is powered by the [wis2-gdc](https://github.com/wmo-im/wis2-gdc) Reference Implementation.

## Deployment

### Initial setup



### Certificates

### Nginx

Nginx is installed on the host system with the following updates to `/etc/nginx/sites-available/gdc.wis2dev.io`:

```
server {
        listen 443 ssl default_server;
        listen [::]:443 ssl default_server;

        ssl_certificate /etc/letsencrypt/live/gdc.wis2dev.io/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/gdc.wis2dev.io/privkey.pem;

        root /var/www/html;

        server_name gdc.wis2dev.io;

        location / {
                proxy_pass http://localhost:8000/;
        }

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Host $server_name;

        add_header 'Access-Control-Allow-Origin' '*';
        add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
        add_header 'Access-Control-Allow-Headers' 'DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type';
}
```

Streaming MQTT over port 8883 requires the following updates in `/etc/nginx/nginx.conf`:


```
stream {
        upstream broker {
                server 127.0.0.1:1883 fail_timeout=1s max_fails=1;
        }
        server {
                ssl_certificate /etc/letsencrypt/live/gdc.wis2dev.io/fullchain.pem;
                ssl_certificate_key /etc/letsencrypt/live/gdc.wis2dev.io/privkey.pem;
                ssl_protocols TLSv1.2;
                listen 8883 ssl;
                proxy_pass broker;
                proxy_connect_timeout 1s;
        }
}
```

```bash
sudo service nginx stop
sudo ln -s /etc/nginx/sites-available/gdc.wis2dev.io /etc/nginx/sites-enabled/gdc.wis2dev.io
sudo service nginx start
```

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

At this point wis2-gdc can be started as follows by running the `Makefile` startup target:

```bash
make up
```

wis2-gdc should then be available at https://gdc.wis2dev.io