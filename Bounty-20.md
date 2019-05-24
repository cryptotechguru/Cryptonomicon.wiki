# Deploy Stats Site

## Metadata

| key | value |
| --- | ----- |
| issue/discussion | [#20](https://github.com/cryptotechguru/Cryptonomicon/issues/20) |
| [Gatekeeper](https://cryptotechguru.github.io/Cryptonomicon/Roles/Gatekeeper) | [@flaxscrip](https://flaxscrip.github.io/flaxscrip-space/) |
| [Keymaster](https://cryptotechguru.github.io/Cryptonomicon/Roles/Keymaster)   | [@macterra](https://macterra.github.io/macterra-space/) |
| [Treasurer](https://cryptotechguru.github.io/Cryptonomicon/Roles/Treasurer)   | [@flaxscrip](https://flaxscrip.github.io/flaxscrip-space/) |
| [Project](https://cryptotechguru.github.io/Cryptonomicon/Projects/)    | [OCEAN](https://cryptotechguru.github.io/Cryptonomicon/Projects/OCEAN.html) |

## Requirements (Gatekeeper)

1. Launch a stats site like [statoshi](https://statoshi.info) for Tesseract testnet 

## Estimate (Keymaster)

| size | hours (P50/P90) | bounty (BTC) |
| ---- | --------------- | ------------ |
| L    | 20/40           | 0.5          |

Plan to deliver:
1. Merge Jorgiminator's modifications from his statoshi branch of Equibit into tesseract-core.
1. Publish a container of the statoshi-enabled tesseract-core.
1. Research and containerize the statsd/Graphite/Grafana stack.
1. Develop a docker-compose app that integrates Tesseract and Grafana.
1. Deploy and configure.

## Bounty (Treasurer)

* Address: https://bounty.cryptotech.guru/TBD
* Currency Network: BTC
* Status: WIP

## Deliverables (Keymaster)

TBD