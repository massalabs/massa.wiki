As a block is heavy, to compare blocks we only compare their hashes.

We choose to keep hash computing explicit instead of implementing cmp trait.

# Example
```rust
assert_eq!(
    retrieved_block.header.compute_hash().unwrap(),
    block.header.compute_hash().unwrap()
);
```