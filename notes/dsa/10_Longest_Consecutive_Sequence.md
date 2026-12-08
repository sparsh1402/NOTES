# Longest Consecutive Sequence

**Topic:** Arrays & Hashing · **Difficulty:** Medium · **Status:** Solved independently (no hints, ~19 min)

---

## Quick Revision

| | |
|---|---|
| **Pattern** | Put everything in a `HashSet`; only start counting at numbers with no `x - 1`, then walk up while `x + len` exists |
| **Core** | `for x in set: if !set.contains(x-1): len = 1; while set.contains(x+len) len++; best = max` |
| **Key insight** | Each number is walked over by the inner loop at most once (only in the run that starts at its sequence's first number), so total work is O(n) despite the nested loop |
| **Complexity** | O(n) average time; O(n) space for the set. Sorting would be O(n log n), which the problem forbids |
| **Traps** | Iterate the **set**, not `nums`, so duplicates don't repeat work; `HashSet` is **not** sorted (`TreeSet` is, but O(log n)); removing from a set inside a for-each over it throws `ConcurrentModificationException` |

**Edge cases:** `[] → 0`, `[0,4] → 1`, `[5,5,5,5] → 1`, `[-1,0,1] → 3`.

---

## Code

```java
public int longestConsecutive(int[] nums) {
    Set<Integer> set = new HashSet<>();
    for (int x : nums) set.add(x);               // O(1) lookups, duplicates collapse
    int longest = 0;
    for (int x : set) {                          // iterate the set: each value once
        if (set.contains(x - 1)) continue;       // not the start of a run
        int len = 1;
        while (set.contains(x + len)) len++;     // walk the run upward
        longest = Math.max(longest, len);
    }
    return longest;
}
```
