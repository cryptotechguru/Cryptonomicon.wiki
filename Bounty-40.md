# Modify block subsidy schedule

## Metadata

| key | value |
| --- | ----- |
| issue/discussion | [#40](https://github.com/cryptotechguru/Cryptonomicon/issues/40) |
| [Gatekeeper](https://cryptotechguru.github.io/Cryptonomicon/Roles/Gatekeeper) | [@flaxscrip](https://flaxscrip.github.io/flaxscrip-space/) |
| [Keymaster](https://cryptotechguru.github.io/Cryptonomicon/Roles/Keymaster)   | [@macterra](https://macterra.github.io/macterra-space/) |
| [Treasurer](https://cryptotechguru.github.io/Cryptonomicon/Roles/Treasurer)   | [@flaxscrip](https://flaxscrip.github.io/flaxscrip-space/) |
| [Project](https://cryptotechguru.github.io/Cryptonomicon/Projects/)    | [Tesseract](https://cryptotechguru.github.io/Cryptonomicon/Projects/Tesseract.html) |

## Requirements (Gatekeeper)

1. Implement the results of [Vote-32](https://github.com/cryptotechguru/Cryptonomicon/wiki/Vote-32) (pre-mine reset to 1000000 tokens)

## Estimate (Keymaster)

| size | hours (P50/P90) | bounty (BTC) |
| ---- | --------------- | ------------ |
| L    | 20/40           | 0.5          |

Plan to deliver:
1. Re-implement the block subsidy function in the code
1. Change the schedule from a logistic curve to a sinusoidal curve so that supply can be capped at exactly 21 million coins
1. Fix the associated unit tests and functional tests
1. Relaunch testnet because this is a change in consensus rules
1. Reset the block explorer site (and possible the stats site)

## Bounty (Treasurer)

* Address: TBD
* Currency Network: BTC
* Status: WIP

## Deliverables (Keymaster)

