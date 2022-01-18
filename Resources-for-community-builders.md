# Resources for community builders

## Dummy network generation

How to launch a dummy network with custom settings and initial coins & rolls repartition

* get a private key and associated public key and address (see wallet_generate_private_key command), these will be referenced as PRI PUB and ADR
* replace `massa-node/base_config/initial_rolls.json` content with
```
{
    "ADR": 100
}
```
* replace `massa-node/base_config/initial_ledger.json` content with
```
{
    "ADR": {
        "balance": "250000000"
    }
}
```
* add or replace `massa-node/config/staking_keys.json`
```
[
  "PRI"
]
```
* edit `massa-node/base_config/config.toml` genesis timestamp line with a [time in millis](https://www.epochconverter.com/) a few minutes in the future
* remove end timestamp line from `massa-node/base_config/config.toml`
* `cargo run` in massa-node folder