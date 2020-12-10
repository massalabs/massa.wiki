Algorithm inspired by

```
F. Cazals, C. Karande,
A note on the problem of reporting maximal cliques,
Theoretical Computer Science,
Volume 407, Issues 1–3,
2008,
Pages 564-568,
ISSN 0304-3975,
https://doi.org/10.1016/j.tcs.2008.05.010.
(http://www.sciencedirect.com/science/article/pii/S0304397508003903)
```

and rewritten by Damir

```rust
extern crate fnv;

use std::collections::{HashMap, HashSet};
use fnv::FnvHasher;
use std::hash::BuildHasherDefault;


type FnvHashMap<K, V> = HashMap<K, V, BuildHasherDefault<FnvHasher>>;
type FnvHashSet<V> = HashSet<V, BuildHasherDefault<FnvHasher>>;

fn find_cliques(gc: &FnvHashMap<u64, FnvHashSet<u64>>) -> Vec<FnvHashSet<u64>> {
    //Algorithm: IK_GPX
    let mut max_cliques: Vec<FnvHashSet<u64>> = Vec::new();

    let mut stack: Vec<(FnvHashSet<u64>, FnvHashSet<u64>, FnvHashSet<u64>)> =
        vec![(FnvHashSet::default(), gc.keys().cloned().collect(), FnvHashSet::default())];

    while let Some((r, mut p, mut x)) = stack.pop() {
        if p.is_empty() && x.is_empty() {
            max_cliques.push(r);
        } else {
            // node from p U x that maximizes cardinality of P inter N[up]
            let u_p = p.union(&x).max_by_key(|u| p.intersection(&gc[u]).count()).unwrap();

            // iterate over p, without the neighbors of u_p
            let p_minus_n_u_p:FnvHashSet<u64> = p.difference(&gc[&u_p]).cloned().collect();
            for u_i in p_minus_n_u_p {
                p.remove(&u_i);
                let mut r_new = r.clone();
                r_new.insert(u_i);
                let n_u_i = &gc[&u_i];
                stack.push((
                    r_new,
                    p.intersection(n_u_i).cloned().collect(),
                    x.intersection(n_u_i).cloned().collect()
                ));
                x.insert(u_i);
            }
        }
    }

    return max_cliques
}
```