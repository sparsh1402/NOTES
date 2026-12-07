# Non-overlapping Intervals

**Topic:** Intervals (Greedy) · **Difficulty:** Medium · **Status:** Solved independently (no hints, ~28 min)

---

## Quick Revision

| | |
|---|---|
| **Pattern** | Greedy: sort by **end**, keep an interval if it starts at or after the last kept end, otherwise remove it |
| **Core** | `lastEnd = first end`; for the rest: `start < lastEnd` → `removed++`; else `lastEnd = end` |
| **Key insight** | The interval that ends earliest leaves the most room for the rest; any optimal answer can swap its first pick for it without losing anything |
| **Complexity** | O(n log n) time; O(n) extra for TimSort on an `int[][]` (plus the copy) |
| **Traps** | Here touching `[1,2],[2,3]` do **not** overlap, so strict `<` (Merge/Insert Interval used `<=`); sorting by start fails on `[[1,6],[3,4],[5,6]]` (gives 2, answer 1) |

**Variant:** if touching counts as overlapping, change `<` to `<=`. Same greedy solves Minimum Number of Arrows to Burst Balloons.

---

## Code

```java
public int eraseOverlapIntervals(int[][] intervals) {
    int[][] sorted = intervals.clone();                        // caller's order untouched
    Arrays.sort(sorted, (a, b) -> Integer.compare(a[1], b[1])); // earliest end first
    int removed = 0;
    int lastKeptEnd = sorted[0][1];
    for (int i = 1; i < sorted.length; i++) {
        if (sorted[i][0] < lastKeptEnd) {
            removed++;                                         // overlaps: drop it (it ends later)
        } else {
            lastKeptEnd = sorted[i][1];                        // touching or after: keep it
        }
    }
    return removed;
}
```
