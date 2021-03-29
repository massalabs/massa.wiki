## Storage

* batch multiple write operations in single transaction (see #154)
* do something better when storage limit is reached: currently every add_block will cause one block deletion. Maybe batch deletions in a separate "cleanup" task...


## Consensus

* optimize Optimize DependencyWaitingBlocks::get_old (see #110)
* maybe generalize parts of misc collections, if you have a great idea.

## Api

* When the API asks for a block slot range, it asks consensus then Storage if available, and combine the results. This could be optimized to avoid calling consensus and/or storage depending on the slot number vs the current slot (see #141)

## Protocol

* Keep a better knowledge of the internal state of nodes we are connected to, and keep them up to date. (see #202)