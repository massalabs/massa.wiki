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
* Then do `cargo run --features test` in massa-node folder
* Then enter:
```
pub static ref GENESIS_TIMESTAMP: MassaTime = if cfg!(feature = "test") { 
     MassaTime::now().unwrap().saturating_add(MassaTime::from(1000 * 60 * 3)) 
 } else { 
     1641754800000.into() 
 }; 
  
 /// TESTNET: time when the blockclique is ended. 
 pub static ref END_TIMESTAMP: Option<MassaTime> = if cfg!(feature = "test") {None} else {Some(1643644800000.into())}; 
```



Note: If the build and start up time takes more than 3 minutes, you should `cargo build --release --features test` and then `cargo run --features test`, otherwise you would bootstrap.