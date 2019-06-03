# Deploy Block Explorer

## Metadata

| key | value |
| --- | ----- |
| issue/discussion | [#19](https://github.com/cryptotechguru/Cryptonomicon/issues/19) |
| [Gatekeeper](https://cryptotechguru.github.io/Cryptonomicon/Roles/Gatekeeper) | [@flaxscrip](https://flaxscrip.github.io/flaxscrip-space/) |
| [Keymaster](https://cryptotechguru.github.io/Cryptonomicon/Roles/Keymaster)   | [@macterra](https://macterra.github.io/macterra-space/) |
| [Treasurer](https://cryptotechguru.github.io/Cryptonomicon/Roles/Treasurer)   | [@flaxscrip](https://flaxscrip.github.io/flaxscrip-space/) |
| [Project](https://cryptotechguru.github.io/Cryptonomicon/Projects/)    | [Tesseract](https://cryptotechguru.github.io/Cryptonomicon/Projects/Tesseract.html) |

## Requirements (Gatekeeper)

1. The Tesseract testnet needs a publicly-accessible block explorer.

## Estimate (Keymaster)

| size | hours (P50/P90) | bounty (BTC) |
| ---- | --------------- | ------------ |
| L    | 20/40           | 0.5          |

The plan involves:
* investigating open source block explorers to adapt
* we will look at:
    * [esplora](https://github.com/Blockstream/esplora) from Blockstream
    * [iquidus](https://github.com/iquidus/explorer) selected by Equibit
* adapting the selected explorer for Tesseract
* building an integrated docker-compose app for deployment in the cloud


## Bounty (Treasurer)

* Address: https://bounty.cryptotech.guru/apps/3R74Af3q8ALdpkvKmiRBwwVGuBGT/crowdfund
* Currency Network: BTC
* Status: WIP (bounty 100% funded)

## Deliverables (Keymaster)

The block explorer is online at http://explorer.tesseract-crypto.io/

![Tesseract block explorer](https://user-images.githubusercontent.com/434644/58209220-9c50a880-7cb4-11e9-91ef-d567555ce2c7.png)

### Implementation Details

* [tesseract-explorer](https://github.com/cryptotechguru/tesseract-explorer) was adapted from [iquidus/explorer](https://github.com/iquidus/explorer) (mainly containerized in the [docker](https://github.com/cryptotechguru/tesseract-explorer/tree/docker) branch).
* A docker container is published at [tesseract-explorer](https://cloud.docker.com/u/macterra/repository/docker/macterra/tesseract-explorer)
* [explorer-docker](https://github.com/cryptotechguru/explorer-docker) is a docker-compose app that integrates the explorer with a tesseract-node, a mongo database, and a database UI (for debugging).

### Deployment Details

* The Tesseract explorer is running on a minimal ($5/month) Docker Droplet in the [Digital Ocean](https://www.digitalocean.com/) cloud.

To run your own explorer:
```
git clone https://github.com/cryptotechguru/explorer-docker.git
cd explorer-docker
docker-compose up -d
docker-compose logs -f
```
Then navigate to `http://localhost:3001`. It will likely take more than 24 hours to index the testnet blockchain, depending on host hardware, bandwidth, and the current chain depth.

### Issues

We have opened several [known issues](https://github.com/cryptotechguru/tesseract-explorer/issues). We are happy to work with the Gatekeeper to negotiate which issues (if any) should be fixed for this bounty and which can be deferred.

### Payment Request
https://bounty.cryptotech.guru/payment-requests/e70af547-8fe8-4f6e-a15c-77bbf8253690
