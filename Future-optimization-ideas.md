## Storage

## Consensus

* double staking

## Pool

* when we remove final (still valid) operations from pool, they can be sent to us again, taking useless space and being propagated uselessly

* flooding with high fee operations will fill the pool and DDoS

## Api

* When the API asks for a block slot range, it asks consensus then Storage if available, and combine the results. This could be optimized to avoid calling consensus and/or storage depending on the slot number vs the current slot (see #141)

## Protocol

* danger of flooding/announcing block knowledge to prevent a node from receiving/sending blocks
