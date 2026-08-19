*GSoC 2026, Data Structures and Benchmarking for Pharo, Persistent Array*

New Data structure: `CTPersistentArray`. What it does, how I tested it, and what the numbers actually say, including the parts where it loses.

## What It Actually Does

A normal Pharo `Array` update is O(1) and destructive, you overwrite a slot and the old value is gone. If you need every historical version (undo/redo, audit trails, time-travel debugging), A simple way to preserve every version is to copy before every mutation, which is O(N) time and O(N) memory per write. Fine occasionally. Not fine if you're doing it thousands of times.

`CTPersistentArray` stores the array as a complete binary tree instead of a flat block: N elements, tree height ⌈log₂ N⌉, data only in the leaves. An update doesn't touch the whole tree, it walks root to leaf along the path for that index, ⌈log₂ N⌉ nodes, and allocates new copies of just those nodes. Every other node keeps pointing at the exact same objects as the previous version.

```
Version 0 (root0)                 Version 1 (root1) after update at index 3
       [*]                                           [*']
      /   \                                         /    \
   [*]    [*]      ──►     shared, untouched  →   [*]   [*']
   / \    / \                                     / \    / \
  1   2  3   4                                   1   2  3'  4  ← shared, untouched
                                                        ↑ only this leaf is new
```

You can check this directly in Pharo with the identity operator, which is worth actually running instead of just trusting the diagram:

```smalltalk
v0 := CTPersistentArray new: 4.
v1 := v0 at: 3 put: 99. "Update index 3, in the right subtree"

(v0 leftSubtree)  == (v1 leftSubtree).    "=> true, shared by pointer"
(v0 rightSubtree) == (v1 rightSubtree).   "=> false, new path was copied"
```

## API

```smalltalk
"Create a Persistent Array of size 8, all slots start nil"
arr0 := CTPersistentArray new: 8.

"Write a value, returns a NEW version, arr0 is unchanged"
arr1 := arr0 at: 3 put: 'hello'.
arr2 := arr1 at: 6 put: 42.

arr0 at: 3.   "=> nil"
arr1 at: 3.   "=> 'hello'"
arr2 at: 3.   "=> 'hello'"

arr3 := CTPersistentArray withAll: #(10 20 30 40 50 60 70 80).
doubled := arr3 collect: [ :each | each * 2 ].
```

Undo/redo falls out of this basically for free. Every write returns a new version instead of mutating in place, so "history" is just a plain `OrderedCollection` of whichever versions you decided to keep:

```smalltalk
history := OrderedCollection new.
arr0 := CTPersistentArray new: 1024.
history add: arr0.

arr1 := arr0 at: 512 put: 'draft'.
history add: arr1.

arr2 := arr1 at: 512 put: 'final'.
history add: arr2.

(history at: 2) at: 512. "=> 'draft', old state, untouched"
arr2 at: 512.            "=> 'final', current state"
```

| Operation | Time | Space (incremental) |
|---|---|---|
| `new: n` | O(N) | O(N) |
| `at: i` | O(log N) | O(1) |
| `at: i put: v` | O(log N) | O(log N) |
| `size` | O(1) | O(1) |
| `collect:` | O(N log N) | O(N) |
| `do:` / `doWithIndex:` | O(N) | O(log N) stack |

## Benchmark Setup

Same ReBench pipeline as the B+ tree and K-D tree posts, 30 invocations per benchmark, Pharo 14+. Three scenarios, each comparing a plain Pharo `Array` against `CTPersistentArray` on a 100,000-element array:

- **Time Travel Sim**: 5,000 sequential updates, keeping every version. The normal-array baseline does a full copy before each write so that it can preserve every version.
- **Shop Inventory Sim**: 50,000 transactions against the array, no history requirement, just mutating in place.
- **Random Index Access**: 1,000,000 reads at random indices, no writes.

## The Numbers

| Scenario | Normal Array | Persistent Array |
| :--- | :--- | :--- |
| Time Travel (5,000 updates, full history kept) | 108,565 ± 188.4 ms, 3,881.67 MB | 132.33 ± 4.3 ms, 11.17 MB |
| Shop Inventory Sim (50,000 transactions, no history) | 119.67 ± 34.4 ms, 0.76 MB | 284 ± 18.1 ms, 97.26 MB |
| Random Index Access (1,000,000 reads) | 122.33 ± 12.8 ms, 0.76 MB | 795 ± 19.6 ms, 544.45 MB |

<img width="800" height="500" alt="persistent_execution_time_chart" src="https://github.com/user-attachments/assets/e9e408ff-a16b-4f07-97a2-b68f0f440c3e" />

<img width="800" height="500" alt="persistent_memory_allocation_chart" src="https://github.com/user-attachments/assets/3f71ace5-38ae-4658-81be-d3d0a3507776" />

Time Travel is the headline number and it's not close: persistent is about 820x faster and uses about 348x less memory. That's the entire pitch for this structure in one row. `copy`-before-every-write means the normal array duplicates all 100,000 slots on every one of 5,000 updates, up to 500 million slot-copies total, and both the allocator and GC feel it directly (0.23% of the normal array's time there is GC, small in relative terms, but that's 0.23% of 108 seconds). Persistent only ever touches the ~17 nodes on the path to the changed leaf, every time.

The other two rows are the honest part. Shop Inventory Sim doesn't actually need history, it's just mutating an array, and there a plain array wins outright: about 2.4x faster and 128x less memory. Random Index Access is pure reads, and persistent is still about 6.5x slower, since every `at:` walks ⌈log₂ 100,000⌉ ≈ 17 tree levels instead of doing one O(1) array index. I didn't expect reads to allocate much, but they do, about 570 bytes per read on average. I haven't dug into which objects account for that yet.

So the real takeaway isn't "persistent array is faster." It's "persistent array is faster than the alternative that gives you the same guarantee." If you don't need every version kept, a normal array wins on both time and memory, and there's no reason to reach for this instead. The moment you actually need history, the comparison flips completely.

## Wrapping Up

Path copying turns "keep every version" from an O(N)-per-write problem into an O(log N)-per-write problem, and the Time Travel numbers show that isn't just a theoretical win, it's an 820x one at this scale. But it's not a free upgrade over a plain array. You're trading O(1) reads and writes for O(log N) ones on every operation, whether or not you ever look at the history. Worth it when you need time travel. Not worth it when you don't.

Same benchmarking process for whatever's next in this series.

Code's at the [Containers-PersistentArray repo](https://github.com/pharo-containers/Containers-PersistentArray) if you want to look at it or run this yourself.
