## Storage

* batch multiple write operations in single transaction (see #154)
* do something better when storage limit is reached: currently every add_block will cause one block deletion. Maybe batch deletions in a separate "cleanup" task...


## Consensus

* optimize Optimize DependencyWaitingBlocks::get_old (see #110)