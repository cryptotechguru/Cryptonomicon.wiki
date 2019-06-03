# Deploy Stats Site

## Metadata

| key | value |
| --- | ----- |
| issue/discussion | [#20](https://github.com/cryptotechguru/Cryptonomicon/issues/20) |
| [Gatekeeper](https://cryptotechguru.github.io/Cryptonomicon/Roles/Gatekeeper) | [@flaxscrip](https://flaxscrip.github.io/flaxscrip-space/) |
| [Keymaster](https://cryptotechguru.github.io/Cryptonomicon/Roles/Keymaster)   | [@macterra](https://macterra.github.io/macterra-space/) |
| [Treasurer](https://cryptotechguru.github.io/Cryptonomicon/Roles/Treasurer)   | [@flaxscrip](https://flaxscrip.github.io/flaxscrip-space/) |
| [Project](https://cryptotechguru.github.io/Cryptonomicon/Projects/)    | [Tesseract](https://cryptotechguru.github.io/Cryptonomicon/Projects/Tesseract.html) |

## Requirements (Gatekeeper)

1. Launch a stats site like [statoshi](https://statoshi.info) for Tesseract testnet 

## Estimate (Keymaster)

| size | hours (P50/P90) | bounty (BTC) |
| ---- | --------------- | ------------ |
| L    | 20/40           | 0.5          |

Plan to deliver:
1. Merge Jorgeminator's modifications from his [statoshi fork](https://github.com/Jorgeminator/equibit-core) of equibit-core into tesseract-core.
1. Publish a container of the statoshi-enabled tesseract-core.
1. Research and containerize the statsd/Graphite/Grafana stack.
1. Develop a docker-compose app that integrates Tesseract and Grafana.
1. Deploy and configure.

## Bounty (Treasurer)

* Address: https://bounty.cryptotech.guru/apps/2iE5DK7PBz74qXJuuCa8i9EgGMqr/crowdfund
* Currency Network: BTC
* Status: WIP (bounty 100% funded)

## Deliverables (Keymaster)

The Tesseract stashosi site is online at http://stats.tesseract-crypto.io

![](https://user-images.githubusercontent.com/434644/58335330-607e2600-7e0f-11e9-8ce4-2ef0b681a574.png)

![](https://user-images.githubusercontent.com/434644/58335281-3e84a380-7e0f-11e9-97ce-d09e58f815a1.png)

![](https://user-images.githubusercontent.com/434644/58335102-de8dfd00-7e0e-11e9-89f4-642c49e53965.png)

### Implementation Details

* The statoshi mods reside in the [statoshi](https://github.com/cryptotechguru/tesseract-core/tree/statoshi) branch of tesseract-core
* The corresponding docker container is published at [macterra/tesseract-node:statoshi](https://cloud.docker.com/repository/docker/macterra/tesseract-node)
* [statoshi-docker](https://github.com/cryptotechguru/statoshi-docker) was forked from https://github.com/hazelcast/docker-grafana-graphite and modified:
    * imports all the dashboards from https://statoshi.info/
    * container is published to [macterra/statoshi-site](https://cloud.docker.com/repository/docker/macterra/statoshi-site)
    * a docker-compose app was added to integrate the Tesseract statoshi node

### Deployment Details

The stats site is running the Google cloud on the same VM hosting the primary Tesseract testnet seed node.

### Issues

Any issues with the stats site should be opened in [statoshi-site issues](https://github.com/cryptotechguru/statoshi-docker/issues/). We will help the Gatekeeper triage them to decide which should be fixed for this bounty and which can be deferred.

### Payment Request
https://bounty.cryptotech.guru/payment-requests/4f0833b7-25b9-42d2-a4df-2cc023fb2398
