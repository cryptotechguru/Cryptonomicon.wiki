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

The Tesseract stashosi site is online at http://stats.tesseract-crypto.io

![](https://user-images.githubusercontent.com/434644/58335330-607e2600-7e0f-11e9-8ce4-2ef0b681a574.png)

![](https://user-images.githubusercontent.com/434644/58335281-3e84a380-7e0f-11e9-97ce-d09e58f815a1.png)

![](https://user-images.githubusercontent.com/434644/58335102-de8dfd00-7e0e-11e9-89f4-642c49e53965.png)